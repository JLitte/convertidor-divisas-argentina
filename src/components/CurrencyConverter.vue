<template>
  <div class="min-vh-100" style="background-color: #ecf0f1;">
    <!-- Header -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-primary">
      <div class="container">
        <a class="navbar-brand d-flex align-items-center" href="#">
          <svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="me-2">
            <line x1="12" y1="1" x2="12" y2="23"></line>
            <path d="M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"></path>
          </svg>
          <span class="fw-bold">Convertidor de Divisas</span>
        </a>
        <span class="navbar-text text-white">
          Argentina - Tasas en Tiempo Real
        </span>
      </div>
    </nav>

    <div class="container py-5">
      <div class="row justify-content-center">
        <div class="col-lg-8">
          <!-- Card principal -->
          <div class="card shadow-lg border-0 mb-4">
            <div class="card-header bg-primary text-white">
              <h5 class="mb-0 d-flex align-items-center">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="me-2">
                  <polyline points="23 6 13.5 15.5 8.5 10.5 1 18"></polyline>
                  <polyline points="17 6 23 6 23 12"></polyline>
                </svg>
                Convertidor de Monedas
              </h5>
            </div>
            <div class="card-body p-4">
              <!-- Alerta de error -->
              <div v-if="error" class="alert alert-danger d-flex align-items-center" role="alert">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="me-2">
                  <circle cx="12" cy="12" r="10"></circle>
                  <line x1="12" y1="8" x2="12" y2="12"></line>
                  <line x1="12" y1="16" x2="12.01" y2="16"></line>
                </svg>
                {{ error }}
              </div>

              <div class="row g-3 mb-4">
                <!-- Cantidad -->
                <div class="col-12">
                  <label class="form-label fw-bold">Cantidad</label>
                  <input
                    type="number"
                    class="form-control form-control-lg"
                    v-model.number="amount"
                    placeholder="Ingrese cantidad"
                    min="0"
                    step="0.01"
                  />
                </div>

                <!-- Moneda origen -->
                <div class="col-md-5">
                  <label class="form-label fw-bold">De</label>
                  <select
                    class="form-select form-select-lg"
                    v-model="fromCurrency"
                  >
                    <option
                      v-for="curr in currencies"
                      :key="curr.code"
                      :value="curr.code"
                    >
                      {{ curr.flag }} {{ curr.code }} - {{ curr.name }}
                    </option>
                  </select>
                </div>

                <!-- Botón swap -->
                <div class="col-md-2 d-flex align-items-end justify-content-center">
                  <button
                    class="btn btn-outline-primary btn-lg"
                    @click="handleSwap"
                    title="Intercambiar monedas"
                  >
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                      <polyline points="23 4 23 10 17 10"></polyline>
                      <polyline points="1 20 1 14 7 14"></polyline>
                      <path d="M3.51 9a9 9 0 0 1 14.85-3.36L23 10M1 14l4.64 4.36A9 9 0 0 0 20.49 15"></path>
                    </svg>
                  </button>
                </div>

                <!-- Moneda destino -->
                <div class="col-md-5">
                  <label class="form-label fw-bold">A</label>
                  <select
                    class="form-select form-select-lg"
                    v-model="toCurrency"
                  >
                    <option
                      v-for="curr in currencies"
                      :key="curr.code"
                      :value="curr.code"
                    >
                      {{ curr.flag }} {{ curr.code }} - {{ curr.name }}
                    </option>
                  </select>
                </div>
              </div>

              <!-- Resultado -->
              <div class="bg-light p-4 rounded-3 border">
                <div v-if="loading" class="text-center">
                  <div class="spinner-border text-primary" role="status">
                    <span class="visually-hidden">Cargando...</span>
                  </div>
                  <p class="mt-2 mb-0 text-muted">Obteniendo tasas...</p>
                </div>
                <div v-else>
                  <div class="text-center mb-3">
                    <h2 class="display-4 text-primary mb-0">
                      {{ formatNumber(convertedAmount) }}
                    </h2>
                    <p class="text-muted mb-0">
                      {{ getCurrencyName(toCurrency) }}
                    </p>
                  </div>
                  
                  <div v-if="exchangeRate" class="text-center border-top pt-3">
                    <p class="mb-1">
                      <strong>Tasa de cambio:</strong> 1 {{ fromCurrency }} = {{ formatNumber(exchangeRate) }} {{ toCurrency }}
                    </p>
                    <p v-if="lastUpdate" class="text-muted small mb-0">
                      Última actualización: {{ formatDate(lastUpdate) }}
                    </p>
                  </div>
                </div>
              </div>

              <div class="text-center mt-3">
                <button
                  class="btn btn-primary"
                  @click="fetchExchangeRate"
                  :disabled="loading"
                >
                  <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="me-2">
                    <polyline points="23 4 23 10 17 10"></polyline>
                    <polyline points="1 20 1 14 7 14"></polyline>
                    <path d="M3.51 9a9 9 0 0 1 14.85-3.36L23 10M1 14l4.64 4.36A9 9 0 0 0 20.49 15"></path>
                  </svg>
                  Actualizar Tasas
                </button>
              </div>
            </div>
          </div>

          <!-- Tasas populares -->
          <div v-if="Object.keys(popularRates).length > 0" class="card shadow border-0">
            <div class="card-header bg-success text-white">
              <h6 class="mb-0">Tasas Populares en Argentina</h6>
            </div>
            <div class="card-body">
              <div class="row g-3">
                <div
                  v-for="(rate, pair) in popularRates"
                  :key="pair"
                  class="col-md-4"
                >
                  <div v-if="rate" class="p-3 bg-light rounded text-center">
                    <div class="fw-bold text-success mb-1">{{ pair }}</div>
                    <div class="h5 mb-0">{{ formatNumber(rate) }}</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Footer -->
    <footer class="bg-dark text-white py-4 mt-5">
      <div class="container text-center">
        <p class="mb-0">
          © 2024 Convertidor de Divisas Argentina | Tasas actualizadas en tiempo real
        </p>
        <small class="text-muted">
          Los datos son proporcionados por ExchangeRate-API
        </small>
      </div>
    </footer>
  </div>
</template>

<script>
import axios from 'axios'

export default {
  name: 'CurrencyConverter',
  data() {
    return {
      amount: 1,
      fromCurrency: 'USD',
      toCurrency: 'ARS',
      exchangeRate: null,
      convertedAmount: 0,
      loading: false,
      error: null,
      lastUpdate: null,
      popularRates: {},
      currencies: [
        { code: 'USD', name: 'Dólar Estadounidense', flag: '🇺🇸' },
        { code: 'EUR', name: 'Euro', flag: '🇪🇺' },
        { code: 'GBP', name: 'Libra Esterlina', flag: '🇬🇧' },
        { code: 'ARS', name: 'Peso Argentino', flag: '🇦🇷' },
        { code: 'BRL', name: 'Real Brasileño', flag: '🇧🇷' },
        { code: 'CLP', name: 'Peso Chileno', flag: '🇨🇱' },
        { code: 'UYU', name: 'Peso Uruguayo', flag: '🇺🇾' },
        { code: 'MXN', name: 'Peso Mexicano', flag: '🇲🇽' },
        { code: 'JPY', name: 'Yen Japonés', flag: '🇯🇵' },
        { code: 'CNY', name: 'Yuan Chino', flag: '🇨🇳' },
        { code: 'CHF', name: 'Franco Suizo', flag: '🇨🇭' },
        { code: 'CAD', name: 'Dólar Canadiense', flag: '🇨🇦' }
      ],
      updateInterval: null
    }
  },
  watch: {
    fromCurrency() {
      this.fetchExchangeRate()
    },
    toCurrency() {
      this.fetchExchangeRate()
    },
    amount() {
      this.calculateConversion()
    }
  },
  mounted() {
    this.fetchExchangeRate()
    // Actualizar cada 5 minutos
    this.updateInterval = setInterval(() => {
      this.fetchExchangeRate()
    }, 300000)
  },
  beforeUnmount() {
    if (this.updateInterval) {
      clearInterval(this.updateInterval)
    }
  },
  methods: {
    async fetchExchangeRate() {
      this.loading = true
      this.error = null
      
      try {
        const response = await axios.get(
          `https://api.exchangerate-api.com/v4/latest/${this.fromCurrency}`
        )
        
        const data = response.data
        const rate = data.rates[this.toCurrency]
        
        this.exchangeRate = rate
        this.calculateConversion()
        this.lastUpdate = new Date()
        
        // Obtener tasas populares para Argentina
        this.popularRates = {
          'USD/ARS': data.rates['ARS'],
          'EUR/ARS': data.rates['EUR'] ? data.rates['ARS'] / data.rates['EUR'] : null,
          'BRL/ARS': data.rates['BRL'] ? data.rates['ARS'] / data.rates['BRL'] : null
        }
        
      } catch (err) {
        this.error = 'No se pudo obtener la tasa de cambio. Intente nuevamente.'
        console.error(err)
      } finally {
        this.loading = false
      }
    },
    calculateConversion() {
      if (this.exchangeRate) {
        this.convertedAmount = (parseFloat(this.amount) || 0) * this.exchangeRate
      }
    },
    handleSwap() {
      const temp = this.fromCurrency
      this.fromCurrency = this.toCurrency
      this.toCurrency = temp
    },
    formatNumber(num) {
      return new Intl.NumberFormat('es-AR', {
        minimumFractionDigits: 2,
        maximumFractionDigits: 2
      }).format(num || 0)
    },
    formatDate(date) {
      return new Intl.DateTimeFormat('es-AR', {
        hour: '2-digit',
        minute: '2-digit',
        second: '2-digit'
      }).format(date)
    },
    getCurrencyName(code) {
      const currency = this.currencies.find(c => c.code === code)
      return currency ? currency.name : code
    }
  }
}
</script>

<style scoped>
.min-vh-100 {
  min-height: 100vh;
}

/* Estilos adicionales para Bootstrap Flatly */
.bg-primary {
  background-color: #2C3E50 !important;
}

.btn-primary {
  background-color: #2C3E50;
  border-color: #2C3E50;
}

.btn-primary:hover {
  background-color: #1a252f;
  border-color: #1a252f;
}

.text-primary {
  color: #2C3E50 !important;
}

.bg-success {
  background-color: #18BC9C !important;
}

.text-success {
  color: #18BC9C !important;
}

.card {
  transition: transform 0.2s;
}

.card:hover {
  transform: translateY(-2px);
}

input[type="number"]::-webkit-inner-spin-button,
input[type="number"]::-webkit-outer-spin-button {
  opacity: 1;
}
</style>