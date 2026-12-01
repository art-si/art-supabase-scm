<template>
  <ArtDrawer ref="drawerRef" :loading="detailLoading" @close="invalidateRequests">
    <ArtAsyncState
      :error="detailError"
      :empty="detailMissing"
      empty-text="暂无单据详情"
      empty-description="该记录暂无可读取详情，请刷新列表或重新加载"
      error-title="单据详情加载失败"
      @retry="loadCurrentDetail"
    >
      <template #empty-action>
        <ElButton type="primary" @click="loadCurrentDetail">重新加载</ElButton>
      </template>
      <div class="flex min-w-0 flex-col gap-4">
        <ArtEntitySummary
          :icon="config.icon"
          :eyebrow="config.eyebrow"
          :title="record.documentNo"
          :description="`${record.project?.projectName || '未命名项目'} · ${record.customer?.customerName || '未命名客户'}`"
        >
          <template #aside>
            <div class="text-right">
              <div class="text-xs text-[var(--art-gray-600)]">{{
                record.kind === 'sales_quotation' ? '不含税总价' : '单据总价'
              }}</div>
              <strong class="text-lg text-[var(--el-color-primary)]">{{
                formatCurrencyValue(record.totalAmount)
              }}</strong>
              <div
                v-if="record.kind === 'sales_quotation'"
                class="text-xs text-[var(--art-gray-600)]"
                >含税总价 {{ formatCurrencyValue(quotationTaxInclusiveTotal) }}</div
              >
            </div>
          </template>
        </ArtEntitySummary>

        <ElTabs v-model="activeTab" class="art-card-xs art-overlay-tab-card">
          <ElTabPane name="base" label="单据信息">
            <div class="space-y-4">
              <ArtSectionCard title="单据基本信息">
                <ArtDescriptions :data="record" :items="documentItems" :columns="3" />
              </ArtSectionCard>

              <ArtSectionCard title="金额汇总">
                <ArtDescriptions :data="record" :items="amountItems" :columns="3" />
              </ArtSectionCard>
            </div>
          </ElTabPane>
          <ElTabPane name="lines" :label="lineSectionTitle">
            <div class="space-y-4">
              <ArtSectionCard
                :title="lineSectionTitle"
                :empty="!record.lines.length"
                empty-title="暂无明细"
                empty-description="单据录入明细后可在此核对物料与数量。"
              >
                <div class="divide-y divide-[var(--el-border-color-lighter)]">
                  <div
                    v-for="(line, index) in record.lines"
                    :key="line.lineId"
                    class="py-4 first:pt-0 last:pb-0"
                  >
                    <div class="flex min-w-0 flex-wrap items-start justify-between gap-x-6 gap-y-2">
                      <div class="flex min-w-0 flex-1 items-start gap-3">
                        <span
                          class="flex size-7 shrink-0 items-center justify-center rounded-md bg-[var(--el-color-primary-light-9)] text-xs font-semibold text-[var(--el-color-primary)]"
                          >{{ index + 1 }}</span
                        >
                        <div class="min-w-0">
                          <div
                            class="break-words text-sm font-semibold text-[var(--art-gray-900)]"
                            >{{ line.materialDescription || '未命名物料' }}</div
                          >
                          <div class="mt-1 break-words text-xs text-[var(--art-gray-600)]"
                            >{{ line.materialCode || '无物料编码'
                            }}<span v-if="line.specification">
                              · {{ line.specification }}</span
                            ></div
                          >
                        </div>
                      </div>
                      <div
                        class="grid w-full grid-cols-3 gap-3 text-right text-sm sm:w-auto sm:min-w-[320px]"
                      >
                        <div
                          ><div class="text-xs text-[var(--art-gray-600)]">数量</div
                          ><div class="mt-1 font-medium tabular-nums"
                            >{{ line.quantity }}
                            {{ unitDisplayName(record.tenantId, line.salesUnit) }}</div
                          ></div
                        >
                        <div
                          ><div class="text-xs text-[var(--art-gray-600)]">单价</div
                          ><div class="mt-1 font-medium tabular-nums">{{
                            formatCurrencyValue(line.unitPrice)
                          }}</div></div
                        >
                        <div
                          ><div class="text-xs text-[var(--art-gray-600)]">金额</div
                          ><div
                            class="mt-1 font-semibold tabular-nums text-[var(--art-gray-900)]"
                            >{{
                              formatCurrencyValue(
                                record.kind === 'sales_order' || record.kind === 'sales_contract'
                                  ? calculateContractLine(line).amount
                                  : Number(line.quantity) *
                                      line.unitPrice *
                                      (1 - (line.discountRate || 0) / 100)
                              )
                            }}</div
                          ></div
                        >
                      </div>
                    </div>
                  </div>
                </div>
              </ArtSectionCard>

              <ArtSectionCard
                v-if="record.fees.length"
                title="费用明细"
                :loading="feeLoading"
                :error="feeError"
                error-title="费用名称加载失败"
                @retry="loadExpenses"
              >
                <div
                  v-for="fee in record.fees"
                  :key="fee.expenseId"
                  class="flex justify-between gap-3 border-b border-[var(--el-border-color-lighter)] py-2 text-sm last:border-0"
                >
                  <span>{{ feeNames.get(fee.expenseId) || '费用定义已变更' }}</span
                  ><strong>{{ formatCurrencyValue(fee.amount) }}</strong>
                </div>
              </ArtSectionCard>
            </div>
          </ElTabPane>
          <ElTabPane
            v-if="config.usePaymentPlans || record.paymentPlans.length"
            name="payments"
            label="收款计划"
          >
            <div class="space-y-4">
              <ArtSectionCard
                title="收款计划"
                :empty="!record.paymentPlans.length"
                empty-title="暂无收款计划"
                empty-description="此单据尚未编制收款计划。"
              >
                <div
                  v-for="plan in record.paymentPlans"
                  :key="plan.id"
                  class="flex flex-wrap justify-between gap-3 border-b border-[var(--el-border-color-lighter)] py-2 text-sm last:border-0"
                >
                  <span>{{ plan.dueDate }} · {{ plan.isAdvance ? '预收' : '应收' }}</span
                  ><strong>{{ plan.ratio }}% · {{ formatCurrencyValue(plan.amount) }}</strong>
                </div>
              </ArtSectionCard>
            </div>
          </ElTabPane>
          <ElTabPane
            v-if="config.useDeliveryPlans || record.deliveryPlans.length"
            name="deliveries"
            label="发货计划"
          >
            <ArtSectionCard
              title="发货计划"
              :empty="!record.deliveryPlans.length"
              empty-title="暂无发货计划"
              empty-description="此单据尚未编制发货计划。"
            >
              <div
                v-for="plan in record.deliveryPlans"
                :key="plan.id"
                class="border-b border-[var(--el-border-color-lighter)] py-2 text-sm last:border-0"
              >
                <strong>{{ plan.plannedDate }} · {{ plan.quantity }}</strong
                ><div class="text-[var(--art-gray-600)]"
                  >{{ plan.location }} {{ plan.address }}</div
                >
              </div>
            </ArtSectionCard>
          </ElTabPane>
          <ElTabPane
            v-if="record.kind === 'sales_contract' || record.clauses.length"
            name="clauses"
            label="合同条款"
          >
            <ArtSectionCard
              title="合同条款"
              :empty="!record.clauses.length"
              empty-title="暂无合同条款"
              empty-description="此合同尚未填写合同条款。"
            >
              <div
                v-for="clause in record.clauses"
                :key="clause.id"
                class="border-b border-[var(--el-border-color-lighter)] py-2 text-sm last:border-0"
              >
                <strong>{{
                  userStore.getDictItemByValue('commonContractClauseType', clause.title)?.label ||
                  clause.title
                }}</strong
                ><p class="mt-1 whitespace-pre-wrap text-[var(--art-gray-600)]">{{
                  clause.content
                }}</p>
              </div>
            </ArtSectionCard>
          </ElTabPane>
          <ElTabPane v-if="record.kind === 'sales_contract'" name="attachments" label="合同附件">
            <ScmContractAttachments
              :model-value="record.details.contractAttachments ?? []"
              :tenant-id="record.tenantId"
              :context-key="record.id"
              readonly
            />
          </ElTabPane>
        </ElTabs>
      </div>
    </ArtAsyncState>
  </ArtDrawer>
</template>

<script setup lang="ts">
  import ArtDescriptions from '@/components/core/base/art-descriptions/index.vue'
  import type { ArtDescriptionItem } from '@/components/core/base/art-descriptions/types'
  import ArtDrawer from '@/components/core/drawers/art-drawer/index.vue'
  import ArtAsyncState from '@/components/core/feedback/art-async-state/index.vue'
  import { useDetailRecord } from '@/hooks/core/useDetailRecord'
  import type { ArtDrawerExpose } from '@/components/core/drawers/art-drawer/types'
  import ArtEntitySummary from '@/components/core/surfaces/art-entity-summary/index.vue'
  import ArtSectionCard from '@/components/core/surfaces/art-section-card/index.vue'
  import ScmContractAttachments from '@scm/views/components/scm-contract-attachments.vue'
  import { formatCurrencyValue } from '@/utils/ui/format'
  import { createFriendlySupabaseError } from '@/utils/supabase/error'
  import { useUnitDisplayNames } from '@/hooks/core/useUnitDisplayNames'
  import { useUserStore } from '@/store/modules/user'
  import { fetchQuoteExpenseOptions, fetchScmSalesDocument, type ScmSalesDocument } from '@scm/api'
  import { scmDocumentConfigs } from '../document-config'
  import { calculateContractLine, calculateQuotationLine } from '../quotation-pricing'

  defineOptions({ name: 'ScmDocumentDetailDrawer' })
  const { loadUnitDisplayNames, unitDisplayName } = useUnitDisplayNames()

  const drawerRef = ref<ArtDrawerExpose<ScmSalesDocument>>()
  const activeTab = ref('base')
  const amountItems: ArtDescriptionItem<ScmSalesDocument>[] = [
    { key: 'subtotal', label: '货品金额', field: 'subtotal', format: 'money' },
    { key: 'feeTotal', label: '费用合计', field: 'feeTotal', format: 'money' },
    { key: 'taxAmount', label: '税金', field: 'taxAmount', format: 'money' },
    { key: 'costTotal', label: '成本', field: 'costTotal', format: 'money' },
    { key: 'grossProfit', label: '毛利', field: 'grossProfit', format: 'money' },
    { key: 'grossMargin', label: '毛利率', value: (row: ScmSalesDocument) => `${row.grossMargin}%` }
  ]
  const recordSeed = ref<ScmSalesDocument>({
    id: '',
    tenantId: '',
    kind: 'sales_quotation',
    documentNo: '',
    documentTypeId: null,
    projectId: null,
    customerId: null,
    sourceId: null,
    status: 'draft',
    documentDate: '',
    deliveryDate: null,
    currency: 'CNY',
    details: {},
    lines: [],
    fees: [],
    paymentPlans: [],
    deliveryPlans: [],
    clauses: [],
    subtotal: 0,
    feeTotal: 0,
    taxAmount: 0,
    costTotal: 0,
    totalAmount: 0,
    grossProfit: 0,
    grossMargin: 0,
    remark: null,
    createdAt: '',
    updatedAt: ''
  })
  const {
    detail,
    activeId,
    loading: detailLoading,
    missing: detailMissing,
    loadError: detailError,
    openDetail,
    loadDetail
  } = useDetailRecord(fetchScmSalesDocument, '单据详情暂时无法加载，请重新加载')
  const record = computed(() => detail.value ?? recordSeed.value)
  let openRevision = 0
  const config = computed(() => scmDocumentConfigs[record.value.kind])
  const lineSectionTitle = computed(
    () =>
      ({
        sales_quotation: '报价明细',
        project_quotation: '工程明细',
        sales_contract: '合同明细',
        sales_order: '订单明细',
        shipping_notice: '发货明细',
        loading: '装车明细'
      })[record.value.kind]
  )
  const quotationTaxInclusiveTotal = computed(() =>
    record.value.lines.reduce((sum, line) => sum + calculateQuotationLine(line).total, 0)
  )
  const userStore = useUserStore()
  const feeNames = ref(new Map<string, string>())
  const feeLoading = ref(false)
  const feeError = ref<Error | null>(null)
  let feeRevision = 0

  async function loadExpenses(): Promise<void> {
    const revision = ++feeRevision
    const tenantId = record.value.tenantId
    feeLoading.value = true
    feeError.value = null
    try {
      const expenses = await fetchQuoteExpenseOptions({ tenantId })
      if (revision !== feeRevision) return
      feeNames.value = new Map((expenses.data ?? []).map((item) => [item.id, item.expenseName]))
    } catch (error) {
      if (revision === feeRevision) {
        feeError.value = createFriendlySupabaseError(error, '费用名称暂时无法加载，请重新加载')
      }
    } finally {
      if (revision === feeRevision) feeLoading.value = false
    }
  }

  const headerItems = computed<ArtDescriptionItem<ScmSalesDocument>[]>(() => [
    { key: 'documentNo', label: config.value.numberLabel, field: 'documentNo' },
    {
      key: 'status',
      label: '单据状态',
      field: 'status',
      dictCode: 'scmDocumentStatus'
    },
    ...(record.value.kind === 'sales_contract'
      ? [
          {
            key: 'contractStatus',
            label: '合同状态',
            field: 'contractStatus',
            dictCode: 'scmSalesContractStatus'
          }
        ]
      : []),
    ...(record.value.kind === 'sales_order'
      ? [
          {
            key: 'orderStatus',
            label: '订单状态',
            field: 'orderStatus',
            dictCode: 'scmSalesOrderStatus'
          }
        ]
      : []),
    {
      key: 'projectName',
      label: '项目名称',
      value: (row: ScmSalesDocument) => row.project?.projectName || '--'
    },
    {
      key: 'customerName',
      label: '客户全称',
      value: (row: ScmSalesDocument) => row.customer?.customerName || '--'
    },
    {
      key: 'sourceNo',
      label: '来源单据',
      value: (row: ScmSalesDocument) => row.source?.documentNo || '--'
    },
    { key: 'documentDate', label: '单据日期', field: 'documentDate' },
    {
      key: 'deliveryDate',
      label: '交货日期',
      value: (row: ScmSalesDocument) => row.deliveryDate || '--'
    },
    { key: 'currency', label: '币种', field: 'currency' },
    { key: 'remark', label: '备注', value: (row: ScmSalesDocument) => row.remark || '--', span: 3 }
  ])
  const detailItems = computed<ArtDescriptionItem<ScmSalesDocument>[]>(() =>
    config.value.fields.map((field) => ({
      key: field.key,
      label: field.label,
      value: (row: ScmSalesDocument) =>
        field.key === 'salespersonId'
          ? row.details.salesperson || '--'
          : field.key === 'contractTotalAmount'
            ? (row.details.contractTotalAmount ?? row.totalAmount)
            : row.details[field.key],
      format: field.key === 'contractTotalAmount' ? 'money' : 'text',
      span: field.span === 24 ? 3 : 1
    }))
  )
  const documentItems = computed(() => [
    ...headerItems.value.filter((item) => item.key !== 'remark'),
    ...detailItems.value,
    ...headerItems.value.filter((item) => item.key === 'remark')
  ])

  async function handleOpen(value: ScmSalesDocument): Promise<void> {
    activeTab.value = 'base'
    const revision = ++openRevision
    ++feeRevision
    feeNames.value = new Map()
    feeError.value = null
    feeLoading.value = false
    recordSeed.value = value
    openDetail(value.id, value)
    await drawerRef.value?.handleOpen(value, {
      title: `查看${config.value.title}`,
      subtitle: '核对单据、明细及金额。',
      size: 'xl',
      contentHeight: 'calc(100vh - 126px)',
      scrollbarAlways: true,
      showFooter: false
    })
    if (revision === openRevision) await loadCurrentDetail()
  }

  async function loadCurrentDetail(): Promise<void> {
    if (!activeId.value) return
    const revision = openRevision
    await loadDetail(activeId.value)
    if (revision !== openRevision || detailError.value || !detail.value) return
    try {
      await Promise.all([
        loadUnitDisplayNames([record.value.tenantId]),
        record.value.fees.length ? loadExpenses() : Promise.resolve()
      ])
    } catch (error) {
      if (revision === openRevision) {
        detailError.value = createFriendlySupabaseError(
          error,
          '单据关联信息暂时无法加载，请重新加载'
        )
      }
    }
  }

  function invalidateRequests(): void {
    ++openRevision
    ++feeRevision
    openDetail('')
  }

  defineExpose({ handleOpen })
</script>
