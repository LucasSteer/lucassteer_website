<template>
  <div
    class="flex flex-col place-content-center m-auto h-20 w-20 tablet:h-24 tablet:w-24 rounded-full border-2 dark:border-4 border-grey-900 dark:border-grey-600"
  >
    <p class="text-center font-bold text-xl tablet:text-2xl">
      {{ year }}
    </p>
  </div>
</template>

<script>
export default {
  name: 'YearBubble',
  props: {
    year: {
      type: String,
      default: '',
    },
  },
};
</script>
