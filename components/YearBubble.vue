<template>
  <div
    class="flex flex-col place-content-center m-auto min-w-16 h-16 min-h-16 w-16 rounded-full border-2 dark:border-4 border-grey-900 dark:border-grey-600"
  >
    <p class="text-center font-bold">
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
