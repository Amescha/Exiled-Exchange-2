<template>
  <div v-if="chart" class="layout-column min-h-0 px-1">
    <div class="flex items-baseline justify-between px-1 pb-1">
      <div class="text-xs text-gray-500">{{ t(":ninja_chart") }}</div>
      <div class="text-xs text-gray-500">
        <span class="text-gray-400">{{ chart.latestText }}</span>
        <span
          v-if="chart.changeText"
          class="pl-2"
          :class="chart.up ? 'text-green-500' : 'text-red-600'"
          >{{ chart.changeText }}</span
        >
      </div>
    </div>
    <div style="height: 24rem">
      <vue-apexcharts
        type="area"
        height="100%"
        width="100%"
        :options="chart.options"
        :series="chart.series"
      />
    </div>
  </div>
  <div
    v-else
    class="flex items-center justify-center text-gray-600"
    style="height: 24rem"
  >
    {{ t(":ninja_chart_empty") }}
  </div>
</template>

<script lang="ts">
import { defineComponent, PropType, computed } from "vue";
import VueApexcharts from "vue3-apexcharts";
import { useI18nNs } from "@/web/i18n";
import { ParsedItem } from "@/parser";
import { usePoeninja, displayRounding } from "@/web/background/Prices";
import { getDetailsId } from "../trends/getDetailsId";

// Tailwind palette the rest of the app's charts already use.
const INK = "#a0aec0"; // gray.500 - the line
const FILL = "#4a5568"; // gray.700 - the area under it
const GRID = "#2d3748"; // gray.800 - recessive grid
const LABEL = "#718096"; // gray.600 - axis text

export default defineComponent({
  components: { VueApexcharts },
  props: {
    item: {
      type: Object as PropType<ParsedItem>,
      required: true,
    },
  },
  setup(props) {
    const { t } = useI18nNs("trade_result");
    const { findPriceByQuery, autoCurrency } = usePoeninja();

    const chart = computed(() => {
      const detailsId = getDetailsId(props.item);
      const entry = detailsId ? findPriceByQuery(detailsId) : null;
      if (!entry?.sparkline?.data) return undefined;

      const points = entry.sparkline.data.filter(
        (p): p is number => p != null,
      );
      if (points.length < 2) return undefined;

      // poe.ninja's sparkline carries the CUMULATIVE percent change across the
      // window, and its final point equals `totalChange`. Together with today's
      // price that pins the whole curve:
      //     price(i) = today / (1 + total/100) * (1 + point(i)/100)
      const total = entry.sparkline.totalChange ?? 0;
      const scale = 1 + total / 100;
      if (!Number.isFinite(scale) || scale <= 0) return undefined;

      const today = autoCurrency(entry.primaryValue);
      const base = today.min / scale;
      const values = points.map((p) =>
        Number((base * (1 + p / 100)).toFixed(4)),
      );
      if (!values.every((v) => Number.isFinite(v) && v >= 0)) return undefined;

      const last = points.length - 1;
      const labels = points.map((_, i) =>
        i === last ? t(":chart_today") : `-${last - i}d`,
      );
      const unit = today.currency;

      return {
        up: total >= 0,
        latestText: `${displayRounding(today.min)} ${unit}`,
        changeText: total ? `${total > 0 ? "+" : ""}${total.toFixed(1)}%` : "",
        series: [{ name: props.item.info.name, data: values }],
        options: {
          chart: {
            toolbar: { show: false },
            zoom: { enabled: false },
            animations: { enabled: false },
            background: "transparent",
            parentHeightOffset: 0,
          },
          // One series, so the heading names it and no legend is needed.
          legend: { show: false },
          dataLabels: { enabled: false },
          stroke: { curve: "smooth", width: 2, colors: [INK] },
          fill: {
            type: "gradient",
            colors: [FILL],
            gradient: { opacityFrom: 0.55, opacityTo: 0.05 },
          },
          markers: { size: 0, hover: { size: 5 } },
          grid: {
            borderColor: GRID,
            strokeDashArray: 3,
            xaxis: { lines: { show: false } },
            padding: { top: 0, right: 8, bottom: 0, left: 8 },
          },
          xaxis: {
            categories: labels,
            axisBorder: { show: false },
            axisTicks: { show: false },
            tooltip: { enabled: false },
            labels: { style: { colors: LABEL, fontSize: "10px" } },
          },
          yaxis: {
            labels: {
              style: { colors: LABEL, fontSize: "10px" },
              formatter: (v: number) => displayRounding(v, false, true),
            },
          },
          tooltip: {
            theme: "dark",
            marker: { show: false },
            y: {
              formatter: (v: number) => `${displayRounding(v)} ${unit}`,
            },
          },
        },
      };
    });

    return { t, chart };
  },
});
</script>
