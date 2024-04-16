<template>
  <div class="flex flex-col space-y-4">
    <div class="box">
      <h4>Payments</h4>
      <PurchaseTable />
    </div>
  </div>
</template>

<script>
/* global process*/

import * as api from '@/account-utils'
import * as format from '@/utils/format'
import PurchaseTable from '@/components/billing/PurchaseTable'

import { mapState } from 'vuex'

export default {
  name: 'Payments',
  data() {
    return {
      addCardError: null,
      addingCard: false,
      copied: false,
      iBalance: null,
      rate: null,
      showAddNewCard: false,

      purchase: null,
      paymentElement: null,
      paymentMethods: []
    }
  },
  components: {
    PurchaseTable
  },
  computed: {
    ...mapState(['account', 'balance', 'progress', 'session']),
    explorerUrlWallet() {
      return `${process.env.VUE_APP_EXPLORER_URL}/wallet/${this.account.wallet.address}`
    },
    formattedBalance() {
      return format.xe(this.balance.total.xe)
    },
    formattedUSDBalance() {
      return format.usd(this.usdBalance, 2)
    },
    usdBalance() {
      return this.balance.total.usd
    }
  },
  methods: {
    async addPaymentMethod() {
      this.addCardError = null
      const return_url = `${document.location.protocol}//${document.location.host}/billing/payments`
      const overlayTimeout = setTimeout(() => {
        this.addingCard = true
      }, 100)
      try {
        const { error } = await this.stripe.confirmSetup({
          elements: this.stripeElements,
          confirmParams: { return_url }
        })
        if (error) {
          clearTimeout(overlayTimeout)
          this.addingCard = false
          if (error.type !== 'validation_error') this.addCardError = error
          throw error
        }
      }
      catch (error) {
        clearTimeout(overlayTimeout)
        console.error(error)
        this.addingCard = false
        if (error.type !== 'validation_error') this.addCardError = error
      }
    },
    cancelAddPaymentMethod() {
      this.addCardError = null
      this.showAddNewCard = false
      this.paymentElement = null
    },
    async handleSetupIntentRedirect() {
      if (this.$route.query.redirect_status === 'succeeded') {
        await api.billing.addPaymentMethod(
          process.env.VUE_APP_ACCOUNT_API_URL,
          this.session._key,
          {
            account: this.account._key,
            name: 'Credit Card',
            stripe: this.$route.query.setup_intent
          }
        )
        const methods = await this.$refs.paymentMethodList.updatePaymentMethods()
        if (methods.length === 1 && !this.account.useCryptoView) {
          // If the account uses fiat view, the sole payment method should be enabled by default
          await api.billing.enableAutoPayment(
            process.env.VUE_APP_ACCOUNT_API_URL,
            this.session._key,
            {
              account: this.account._key,
              paymentMethod: methods[0]._key
            }
          )
          this.$refs.paymentMethodList.updatePaymentMethods()
          // Redirect to getting started
          if (!this.progress.all) this.$router.push('/getting-started')
        }
      }
    },
    onCancelStripe() {
      this.addCardError = null
      this.addingCard = false
    },
    onUpdatePaymentMethods(paymentMethods) {
      this.paymentMethods = paymentMethods
    },
    async startAddPaymentMethod() {
      if (this.showAddNewCard) return
      const { setup } = await api.billing.createStripeSetupIntent(
        process.env.VUE_APP_ACCOUNT_API_URL,
        this.session._key,
        this.account._key
      )
      this.stripeElements = this.stripe.elements({ clientSecret: setup.client_secret })
      this.paymentElement = this.stripeElements.create('payment')
      this.paymentElement.mount(this.$refs.paymentElement)
      this.showAddNewCard = true
    }
  },
  mounted() {
    this.handleSetupIntentRedirect()
  }
}
</script>

<style scoped>
.currency {
  @apply border border-gray-500 rounded w-full py-2 px-4;
}

.addNewPayment__form {
  @apply bg-gray-100;
  width: 330px;
}
.addNewPayment__button {
  @apply flex items-center bg-gray-100 text-gray-500 border border-dashed border-gray-300 rounded-md w-full mt-2 cursor-pointer;
  width: 330px;
  height: 133px;
}
.addNewPayment__button:hover {
  @apply border-green text-green;
  border-style: solid;
}

/* remove input defualy focus and arrows */
input:focus {
  outline: none;
}
/* Chrome, Safari, Edge, Opera */
input::-webkit-outer-spin-button,
input::-webkit-inner-spin-button {
  -webkit-appearance: none;
  margin: 0;
}
/* Firefox */
input[type=number] {
  -moz-appearance: textfield;
  @apply w-full;
}

@media (max-width: 400px) {
  .payment__form {
    width: 100%
  }

  .addNewPayment__form, .addNewPayment__button {
    width: 100%;
  }
}
</style>
