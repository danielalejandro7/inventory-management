<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Set your available budget and we'll recommend items to restock based on demand forecasts.</p>
    </div>

    <div v-if="loading" class="loading">Loading recommendations...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>

      <!-- Budget Slider -->
      <div class="card budget-card">
        <div class="budget-header">
          <div>
            <h3 class="card-title">Available Budget</h3>
            <p class="budget-hint">Drag the slider to set your restocking budget</p>
          </div>
          <div class="budget-display">
            <span class="budget-amount">${{ formatNumber(budget) }}</span>
            <span class="budget-sub">of $500,000 max</span>
          </div>
        </div>
        <input
          type="range"
          class="budget-slider"
          min="0"
          max="500000"
          step="5000"
          v-model.number="budget"
        />
        <div class="slider-labels">
          <span>$0</span>
          <span>$125K</span>
          <span>$250K</span>
          <span>$375K</span>
          <span>$500K</span>
        </div>
      </div>

      <!-- Summary Bar -->
      <div class="summary-bar">
        <div class="summary-item">
          <span class="summary-label">Items to Restock</span>
          <span class="summary-value">{{ recommended.length }}</span>
        </div>
        <div class="summary-item">
          <span class="summary-label">Total Cost</span>
          <span class="summary-value">${{ formatNumber(totalCost) }}</span>
        </div>
        <div class="summary-item">
          <span class="summary-label">Budget Remaining</span>
          <span class="summary-value" :class="budgetRemaining < 0 ? 'danger' : 'success'">
            ${{ formatNumber(budgetRemaining) }}
          </span>
        </div>
        <div class="summary-item">
          <span class="summary-label">Budget Used</span>
          <div class="mini-progress">
            <div class="mini-progress-fill" :style="{ width: Math.min(budgetUsedPct, 100) + '%' }"></div>
          </div>
          <span class="summary-pct">{{ budgetUsedPct.toFixed(0) }}%</span>
        </div>
      </div>

      <!-- Recommendations Table -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Items</h3>
          <span class="card-hint">Sorted by forecasted demand — highest priority first</span>
        </div>

        <div v-if="recommended.length === 0" class="empty-state">
          Increase your budget to see restocking recommendations.
        </div>
        <div v-else class="table-container">
          <table class="restock-table">
            <thead>
              <tr>
                <th>Item</th>
                <th>SKU</th>
                <th>Trend</th>
                <th class="right">Current Demand</th>
                <th class="right">Forecasted Demand</th>
                <th class="right">Qty to Order</th>
                <th class="right">Unit Cost</th>
                <th class="right">Line Total</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommended" :key="item.sku">
                <td><strong>{{ item.name }}</strong></td>
                <td class="sku">{{ item.sku }}</td>
                <td>
                  <span :class="['badge', trendClass(item.trend)]">{{ item.trend }}</span>
                </td>
                <td class="right">{{ item.current_demand }}</td>
                <td class="right">{{ item.forecasted_demand }}</td>
                <td class="right">{{ item.restock_quantity }}</td>
                <td class="right">${{ item.unit_cost.toFixed(2) }}</td>
                <td class="right"><strong>${{ formatNumber(item.total_cost) }}</strong></td>
              </tr>
            </tbody>
            <tfoot>
              <tr>
                <td colspan="7" class="right foot-label">Total</td>
                <td class="right"><strong>${{ formatNumber(totalCost) }}</strong></td>
              </tr>
            </tfoot>
          </table>
        </div>
      </div>

      <!-- Place Order -->
      <div class="action-bar">
        <div class="action-info" v-if="recommended.length > 0">
          <span>{{ recommended.length }} item{{ recommended.length !== 1 ? 's' : '' }} &middot; ${{ formatNumber(totalCost) }} &middot; Expected delivery in <strong>7 days</strong></span>
        </div>
        <button
          class="place-order-btn"
          :disabled="recommended.length === 0 || submitting || submitted"
          @click="placeOrder"
        >
          <span v-if="submitting">Placing Order...</span>
          <span v-else-if="submitted">Order Placed</span>
          <span v-else>Place Order</span>
        </button>
      </div>

      <!-- Success Banner -->
      <div v-if="submitted && lastOrder" class="success-banner">
        <div class="success-icon">
          <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
            <path d="M4 10l4 4 8-8" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </div>
        <div class="success-text">
          <strong>Order {{ lastOrder.id }} submitted.</strong>
          Expected delivery by {{ lastOrder.expected_delivery }}.
          View it in the <router-link to="/orders">Orders tab</router-link>.
        </div>
      </div>

    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const loading = ref(true)
    const error = ref(null)
    const allRecommendations = ref([])
    const budget = ref(100000)
    const submitting = ref(false)
    const submitted = ref(false)
    const lastOrder = ref(null)

    // Greedy fill: pick highest-demand items until budget is exhausted
    const recommended = computed(() => {
      let remaining = budget.value
      const result = []
      for (const item of allRecommendations.value) {
        if (item.total_cost <= remaining) {
          result.push(item)
          remaining -= item.total_cost
        }
      }
      return result
    })

    const totalCost = computed(() => recommended.value.reduce((s, i) => s + i.total_cost, 0))
    const budgetRemaining = computed(() => budget.value - totalCost.value)
    const budgetUsedPct = computed(() => budget.value > 0 ? (totalCost.value / budget.value) * 100 : 0)

    const loadRecommendations = async () => {
      try {
        loading.value = true
        allRecommendations.value = await api.getRestockingRecommendations()
      } catch (err) {
        error.value = 'Failed to load recommendations: ' + err.message
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      if (recommended.value.length === 0) return
      submitting.value = true
      try {
        const order = await api.submitRestockingOrder({
          items: recommended.value.map(i => ({
            sku: i.sku,
            name: i.name,
            quantity: i.restock_quantity,
            unit_cost: i.unit_cost,
            total_cost: i.total_cost,
          })),
          total_cost: totalCost.value,
          budget: budget.value,
        })
        lastOrder.value = order
        submitted.value = true
      } catch (err) {
        error.value = 'Failed to place order: ' + err.message
      } finally {
        submitting.value = false
      }
    }

    const trendClass = (trend) => {
      if (trend === 'increasing') return 'success'
      if (trend === 'decreasing') return 'danger'
      return 'info'
    }

    const formatNumber = (n) => Math.round(n).toLocaleString()

    onMounted(loadRecommendations)

    return {
      loading, error, budget, recommended,
      totalCost, budgetRemaining, budgetUsedPct,
      submitting, submitted, lastOrder,
      placeOrder, trendClass, formatNumber,
    }
  }
}
</script>

<style scoped>
.page-header { margin-bottom: 1.5rem; }
.page-header h2 { font-size: 1.5rem; font-weight: 700; color: #0f172a; margin-bottom: 0.25rem; }
.page-header p { color: #64748b; font-size: 0.875rem; }

/* Budget Card */
.budget-card { margin-bottom: 1rem; }
.budget-header { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 1.25rem; }
.budget-hint { font-size: 0.8rem; color: #94a3b8; margin-top: 0.2rem; }
.budget-display { text-align: right; }
.budget-amount { display: block; font-size: 2rem; font-weight: 700; color: #0f172a; letter-spacing: -0.04em; }
.budget-sub { font-size: 0.75rem; color: #94a3b8; }

.budget-slider {
  width: 100%;
  height: 6px;
  -webkit-appearance: none;
  appearance: none;
  background: linear-gradient(to right, #3b82f6 0%, #3b82f6 var(--pct, 20%), #e2e8f0 var(--pct, 20%), #e2e8f0 100%);
  border-radius: 9999px;
  outline: none;
  cursor: pointer;
}
.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 20px; height: 20px;
  border-radius: 50%;
  background: #3b82f6;
  border: 3px solid white;
  box-shadow: 0 0 0 2px #3b82f6;
  cursor: pointer;
}
.slider-labels { display: flex; justify-content: space-between; margin-top: 0.5rem; font-size: 0.72rem; color: #94a3b8; }

/* Summary Bar */
.summary-bar {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1rem;
  margin-bottom: 1rem;
}
.summary-item {
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  padding: 0.875rem 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}
.summary-label { font-size: 0.75rem; font-weight: 600; text-transform: uppercase; letter-spacing: 0.05em; color: #64748b; }
.summary-value { font-size: 1.25rem; font-weight: 700; color: #0f172a; }
.summary-value.danger { color: #dc2626; }
.summary-value.success { color: #16a34a; }
.summary-pct { font-size: 0.8rem; color: #64748b; }
.mini-progress { height: 6px; background: #e2e8f0; border-radius: 9999px; overflow: hidden; margin-top: 2px; }
.mini-progress-fill { height: 100%; background: #3b82f6; border-radius: 9999px; transition: width 0.3s ease; }

/* Table */
.card-header { display: flex; justify-content: space-between; align-items: center; padding: 1rem 1.25rem; border-bottom: 1px solid #e2e8f0; }
.card-title { font-size: 0.95rem; font-weight: 600; color: #0f172a; }
.card-hint { font-size: 0.78rem; color: #94a3b8; }

.restock-table { width: 100%; border-collapse: collapse; font-size: 0.875rem; }
.restock-table th { padding: 0.625rem 1rem; text-align: left; font-size: 0.72rem; font-weight: 600; text-transform: uppercase; letter-spacing: 0.05em; color: #64748b; background: #f8fafc; border-bottom: 1px solid #e2e8f0; }
.restock-table td { padding: 0.75rem 1rem; border-bottom: 1px solid #f1f5f9; color: #334155; }
.restock-table tbody tr:last-child td { border-bottom: none; }
.restock-table tbody tr:hover { background: #f8fafc; }
.restock-table tfoot td { padding: 0.75rem 1rem; border-top: 2px solid #e2e8f0; font-size: 0.875rem; color: #0f172a; background: #f8fafc; }
.right { text-align: right; }
.foot-label { color: #64748b; font-weight: 600; }
.sku { font-family: 'Monaco', 'Courier New', monospace; font-size: 0.8rem; color: #2563eb; }

.empty-state { padding: 3rem; text-align: center; color: #94a3b8; font-size: 0.875rem; }

/* Action Bar */
.action-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 1rem;
  padding: 1rem 0;
}
.action-info { font-size: 0.875rem; color: #64748b; }
.place-order-btn {
  padding: 0.75rem 2rem;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.15s;
  font-family: inherit;
}
.place-order-btn:hover:not(:disabled) { background: #1d4ed8; }
.place-order-btn:disabled { background: #94a3b8; cursor: not-allowed; }

/* Success Banner */
.success-banner {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 1rem 1.25rem;
  background: #f0fdf4;
  border: 1px solid #86efac;
  border-radius: 10px;
  margin-top: 0.5rem;
}
.success-icon {
  width: 32px; height: 32px;
  background: #16a34a;
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}
.success-text { font-size: 0.875rem; color: #15803d; }
.success-text a { color: #15803d; font-weight: 600; }

.badge { padding: 0.2rem 0.6rem; border-radius: 4px; font-size: 0.72rem; font-weight: 600; text-transform: capitalize; }
.badge.success { background: #dcfce7; color: #15803d; }
.badge.danger  { background: #fee2e2; color: #dc2626; }
.badge.info    { background: #dbeafe; color: #1d4ed8; }

.card {
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  overflow: hidden;
  margin-bottom: 1rem;
}
.card.budget-card { padding: 1.25rem; }
</style>
