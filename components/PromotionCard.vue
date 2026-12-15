<template>
  <section
    class="rounded-lg px-6 py-4 flex flex-col gap-2 tablet:gap-4 shadow-card forced-colors:border-2 forced-colors:border-systemColors-ButtonBorder dark:shadow-none dark:border-2 dark:border-grey-400"
  >
    <h3
      class="text-xl tablet:text-2xl tablet:px-4 font-bold tracking-wide leading-5 text-green-baseLarge dark:text-greenDarkMode-baseLarge"
    >
      {{ ecRole }}
    </h3>
    <div class="mx-4 tablet:mx-0 flex flex-col gap-2 tablet:gap-4">
      <div
        class="border-b-2 align-middle border-grey-400 dark:border-grey-200"
      />
      <timeline-badge :start="start" :end="end" compact />
    </div>
    <slot />
  </section>
</template>

<script>
export default {
  name: 'PromotionCard',
  props: {
    ecRole: {
      type: String,
      default: '',
    },
    start: {
      type: String,
      required: true,
    },
    end: {
      type: String,
    },
  },
};
</script>
