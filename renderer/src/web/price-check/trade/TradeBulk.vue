<template>
  <div v-if="!error" class="layout-column min-h-0" style="height: auto">
    <!-- @TODO: fix "Matched" text jumping (min-height: 22px) -->
    <div
      class="mb-2 flex pl-2 justify-between items-baseline"
      style="min-height: 1.375rem"
    >
      <div class="flex items-center text-gray-500">
        <span class="mr-1">{{ t(":matched") }}</span>
        <span v-if="!result" class="text-gray-600">...</span>
        <div v-else class="flex items-center">
          <button
            class="btn flex items-center mr-1"
            :style="{
              background:
                selectedCurr !== 'xchgExalted' ? 'transparent' : undefined,
            }"
            @click="selectedCurr = 'xchgExalted'"
          >
            <img src="/images/exa.png" class="trade-bulk-currency-icon" />
            <span>{{ result.xchgExalted.listed.value?.total ?? "?" }}</span>
          </button>
          <button
            class="btn flex items-center mr-1"
            :style="{
              background:
                selectedCurr !== 'xchgChaos' ? 'transparent' : undefined,
            }"
            @click="selectedCurr = 'xchgChaos'"
          >
            <img src="/images/chaos.png" class="trade-bulk-currency-icon" />
            <span>{{ result.xchgChaos.listed.value?.total ?? "?" }}</span>
          </button>
          <button
            class="btn flex items-center mr-1"
            :style="{
              background:
                selectedCurr !== 'xchgStable' ? 'transparent' : undefined,
            }"
            @click="selectedCurr = 'xchgStable'"
          >
            <img src="/images/divine.png" class="trade-bulk-currency-icon" />
            <span>{{ result.xchgStable.listed.value?.total ?? "?" }}</span>
          </button>
          <span class="ml-1"
            ><online-filter :filters="filters" api="bulk"
          /></span>
        </div>
      </div>
      <trade-links v-if="result" :get-link="makeTradeLink" />
    </div>
    <bulk-price-chart v-if="showChart" :item="item" />
    <div v-else class="layout-column overflow-y-auto overflow-x-hidden">
      <table class="table-stripped w-full">
        <thead>
          <tr class="text-left">
            <th class="trade-table-heading">
              <div class="px-2">{{ t(":price") }}</div>
            </th>
            <th class="trade-table-heading">
              <div
                class="pl-1 pr-2 flex text-xs"
                style="line-height: 1.3125rem"
              >
                <span class="w-8 inline-block text-right -ml-px mr-px">{{
                  selectedCurr === "xchgExalted"
                    ? "exalt"
                    : selectedCurr === "xchgChaos"
                      ? "chaos"
                      : "div"
                }}</span
                ><span>{{ "\u2009" }}/{{ "\u2009" }}</span
                ><span class="w-8 inline-block">{{ t(":bulk") }}</span>
              </div>
            </th>
            <th class="trade-table-heading">
              <div class="px-1">{{ t(":stock") }}</div>
            </th>
            <th class="trade-table-heading">
              <div class="px-1">{{ t(":fulfill") }}</div>
            </th>
            <th class="trade-table-heading" :class="{ 'w-full': !showSeller }">
              <div class="pr-2 pl-4">
                <span class="ml-1" style="padding-left: 0.375rem">{{
                  t(":listed")
                }}</span>
              </div>
            </th>
            <th v-if="showSeller" class="trade-table-heading w-full">
              <div class="px-2">{{ t(":seller") }}</div>
            </th>
          </tr>
        </thead>
        <tbody style="overflow: scroll">
          <template v-for="(result, idx) in selectedResults">
            <tr v-if="!result" :key="idx">
              <td colspan="100" class="text-transparent">***</td>
            </tr>
            <tr v-else :key="result.id">
              <td class="px-2">
                {{
                  Number((result.exchangeAmount / result.itemAmount).toFixed(4))
                }}
              </td>
              <td class="pl-1 whitespace-nowrap">
                <span class="w-8 inline-block text-right">{{
                  result.exchangeAmount
                }}</span
                ><span>{{ "\u2009" }}/{{ "\u2009" }}</span
                ><span class="w-8 inline-block">{{ result.itemAmount }}</span>
              </td>
              <td class="px-1 text-right">{{ result.stock }}</td>
              <td class="px-1 text-right">
                <i
                  v-if="result.stock < result.itemAmount"
                  class="fas fa-exclamation-triangle mr-1 text-gray-500"
                ></i
                >{{ Math.floor(result.stock / result.itemAmount) }}
              </td>
              <td class="pr-2 pl-4 whitespace-nowrap">
                <div class="inline-flex items-center">
                  <div
                    class="account-status"
                    :class="result.accountStatus"
                  ></div>
                  <div class="ml-1 font-sans text-xs">
                    {{ result.relativeDate }}
                  </div>
                </div>
                <span
                  v-if="!showSeller && result.isMine"
                  class="rounded px-1 text-gray-800 bg-gray-400 ml-1"
                  >{{ t("You") }}</span
                >
              </td>
              <td v-if="showSeller" class="px-2 whitespace-nowrap">
                <span
                  v-if="result.isMine"
                  class="rounded px-1 text-gray-800 bg-gray-400"
                  >{{ t("You") }}</span
                >
                <span v-else class="font-sans text-xs">{{
                  showSeller === "ign" ? result.ign : result.accountName
                }}</span>
              </td>
            </tr>
          </template>
        </tbody>
      </table>
    </div>
  </div>
  <ui-error-box class="mb-4" v-else>
    <template #name>{{ t(":error") }}</template>
    <p>Error: {{ error }}</p>
    <template #actions>
      <button class="btn" @click="execSearch">{{ t("Retry") }}</button>
      <button class="btn" @click="openTradeLink">{{ t("Browser") }}</button>
    </template>
  </ui-error-box>
</template>

<script lang="ts">
import {
  defineComponent,
  PropType,
  computed,
  watch,
  shallowRef,
  inject,
} from "vue";
import { useI18nNs } from "@/web/i18n";
import UiErrorBox from "@/web/ui/UiErrorBox.vue";
import { createTradeRequest } from "./pathofexile-bulk";
import { getTradeEndpoint } from "./common";
import { AppConfig } from "@/web/Config";
import { ItemFilters } from "../filters/interfaces";
import { ParsedItem } from "@/parser";
import { PriceCheckWidget } from "@/web/overlay/interfaces";
import { artificialSlowdown } from "./artificial-slowdown";
import OnlineFilter from "./OnlineFilter.vue";
import TradeLinks from "./TradeLinks.vue";
import { Host } from "@/web/background/IPC";
import { useBulkApi } from "./bulk-api";
import { usePoeninja } from "@/web/background/Prices";
import { getDetailsId } from "../trends/getDetailsId";
import BulkPriceChart from "./BulkPriceChart.vue";

const slowdown = artificialSlowdown(900);

export default defineComponent({
  components: { OnlineFilter, TradeLinks, UiErrorBox, BulkPriceChart },
  props: {
    filters: {
      type: Object as PropType<ItemFilters>,
      required: true,
    },
    item: {
      type: Object as PropType<ParsedItem>,
      required: true,
    },
  },
  setup(props) {
    const widget = computed(() => AppConfig<PriceCheckWidget>("price-check")!);
    const { error, result, search } = useBulkApi();
    const { findPriceByQuery, xchgRate } = usePoeninja();

    const showBrowser = inject<(url: string) => void>("builtin-browser")!;

    const useExalts = computed(() => widget.value.coreCurrency === "exalted");

    const selectedCurr = shallowRef<"xchgExalted" | "xchgChaos" | "xchgStable">(
      // only does this check on first load, otherwise will use last used currency
      widget.value.coreCurrency === "exalted" ? "xchgExalted" : "xchgChaos",
    );

    watch(
      () => props.item,
      (item) => {
        slowdown.reset(item);
      },
      { immediate: true },
    );

    const selectedResults = computed(() => {
      const arr = Array(8);
      if (!slowdown.isReady.value || !result.value) return arr;

      const listed = result.value[selectedCurr.value].listedLazy.value;
      arr.splice(0, listed.length, ...listed);
      return arr;
    });

    type CurrencyTab = "xchgExalted" | "xchgChaos" | "xchgStable";

    // Price of one item in a given tab's currency. Uses the median rather than
    // the cheapest listing, so a single mispriced offer cannot drag it away.
    function unitPrice(tab: CurrencyTab): number | undefined {
      const listings = result.value?.[tab].listed.value?.listed;
      if (!listings?.length) return undefined;
      const prices = listings
        .map((listing) => listing.exchangeAmount / listing.itemAmount)
        .filter((price) => Number.isFinite(price) && price > 0)
        .sort((a, b) => a - b);
      return prices.length ? prices[Math.floor(prices.length / 2)] : undefined;
    }

    // Range a price reads comfortably in. Outside it another currency is better.
    const READABLE_MIN = 0.1;
    const READABLE_MAX = 1000;

    // poe.ninja's Currency Exchange price for this item, in divines.
    // This is the in-game exchange, which is a different venue from the trade
    // site listings below, so it is the honest reference for which currency a
    // price should be read in.
    function ninjaDivineValue(): number | undefined {
      const detailsId = getDetailsId(props.item);
      const entry = detailsId ? findPriceByQuery(detailsId) : null;
      return entry?.primaryValue;
    }

    // Preferred: let the Currency Exchange rate decide the tab. `xchgRate` is
    // how much of the core currency one divine is worth.
    function pickByNinja(): CurrencyTab | undefined {
      const inDivines = ninjaDivineValue();
      const perDivine = xchgRate.value;
      if (inDivines == null || !perDivine) return undefined;
      const inCore = inDivines * perDivine;
      if (!Number.isFinite(inCore) || inCore <= 0) return undefined;
      return inCore >= READABLE_MIN && inCore <= READABLE_MAX
        ? useExalts.value
          ? "xchgExalted"
          : "xchgChaos"
        : "xchgStable";
    }

    // Fallback when poe.ninja has no price: judge from the listings themselves.
    // Previously the tab was picked by listing COUNT, which could show a 20 ex
    // item on the chaos tab (as 28) and read as if it were 20 ex. Pick the tab
    // whose price lands in a readable range instead, core currency first.
    function pickByPrice(): CurrencyTab | undefined {
      const core: CurrencyTab = useExalts.value ? "xchgExalted" : "xchgChaos";
      const order: CurrencyTab[] = [
        core,
        "xchgStable",
        core === "xchgExalted" ? "xchgChaos" : "xchgExalted",
      ];
      const candidates = order
        .map((tab) => ({ tab, price: unitPrice(tab) }))
        .filter(
          (c): c is { tab: CurrencyTab; price: number } => c.price !== undefined,
        );
      if (!candidates.length) return undefined;
      return (
        candidates.find(
          (c) => c.price >= READABLE_MIN && c.price <= READABLE_MAX,
        )?.tab ??
        // Nothing lands in range, so take whichever sits closest to 1.
        candidates.reduce((a, b) =>
          Math.abs(Math.log10(a.price)) <= Math.abs(Math.log10(b.price)) ? a : b,
        ).tab
      );
    }

    watch(result, () => {
      if (widget.value.smartCurrency) {
        // poe.ninja (the in-game Currency Exchange) first, listings second.
        const picked = pickByNinja() ?? pickByPrice();
        if (picked) {
          selectedCurr.value = picked;
          return;
        }
        // No price from either source, fall through to the count-based pick.
      }

      // TODO: If we start having more than just ex & c, this is not scalable
      const stableTotal = result.value?.xchgStable.listed.value?.total;
      const exaltedTotal = result.value?.xchgExalted.listed.value?.total;
      const chaosTotal = result.value?.xchgChaos.listed.value?.total;

      if (stableTotal == null) {
        selectedCurr.value = useExalts.value ? "xchgExalted" : "xchgChaos";
      } else if (exaltedTotal == null) {
        selectedCurr.value = "xchgStable";
      } else if (chaosTotal == null) {
        selectedCurr.value = "xchgStable";
      } else {
        if (useExalts.value) {
          selectedCurr.value =
            stableTotal > exaltedTotal ? "xchgStable" : "xchgExalted";
        } else {
          selectedCurr.value =
            stableTotal > chaosTotal ? "xchgStable" : "xchgChaos";
        }
      }
    });

    function makeTradeLink(_have?: string[]) {
      const have =
        _have ??
        (selectedCurr.value === "xchgStable"
          ? ["divine"]
          : selectedCurr.value === "xchgExalted"
            ? ["exalted"]
            : ["chaos"]);
      const httpPostBody = createTradeRequest(props.filters, props.item, have);
      const httpGetQuery = { exchange: httpPostBody.query };
      return `https://${getTradeEndpoint()}/trade2/exchange/poe2/${props.filters.trade.league}?q=${JSON.stringify(httpGetQuery)}`;
    }

    const { t } = useI18nNs("trade_result");

    return {
      t,
      error,
      result,
      selectedResults,
      selectedCurr,
      execSearch: () => {
        search(props.item, props.filters);
      },
      showSeller: computed(() => widget.value.showSeller),
      // Currency listings on the trade site are thin and scattered; the
      // Currency Exchange trend is the useful thing to show in their place.
      showChart: computed(() => widget.value.bulkShowChart),
      makeTradeLink,
      openTradeLink() {
        if (widget.value.builtinBrowser && Host.isElectron) {
          showBrowser(makeTradeLink(["mirror"]));
        } else {
          window.open(makeTradeLink(["mirror"]));
        }
      },
    };
  },
});
</script>

<style lang="postcss">
.trade-bulk-currency-icon {
  width: 1.75rem;
  height: 1.75rem;
  margin: -0.4375rem;
  margin-right: 0.125rem;
  filter: grayscale(1);
}

.trade-table-heading {
  @apply whitespace-nowrap;
}
</style>
