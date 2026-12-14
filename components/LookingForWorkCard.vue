<template>
  <div
    class="px-6 pb-4 desktop:w-7/12 m-auto shadow-card rounded-lg forced-colors:border-4 forced-colors:border-systemColors-ButtonBorder dark:shadow-none dark:border-4 dark:border-grey-400"
  >
    <h2
      class="my-4 text-2xl tablet:text-3xl tracking-widest font-bold text-green-baseLarge dark:text-greenDarkMode-baseLarge"
    >
      Hiring?
    </h2>
    <div class="w-auto mx-4 border-b-2 border-grey-400 dark:border-grey-200" />
    <p class="pt-4 tablet:pt-6">
      I'm ready to start my next chapter! If you have an exciting opportunity to
      share with me, connect with me on
      <InlineLink url="https://www.linkedin.com/in/lucassteer/"
        >LinkedIn</InlineLink
      >
      or email me directly at
      <InlineLink url="mailto:lucassteer@gmail.com"
        >lucassteer@gmail.com</InlineLink
      >.
    </p>
    <p class="pt-4">Read on to learn more about my experiences so far...</p>
  </div>
</template>

<script>
export default {
  name: 'ExperienceCard',
  props: {
    company: {
      type: String,
      default: '',
    },
    imgSrc: {
      type: String,
      default: '',
    },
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
    location: {
      type: String,
      default: '',
    },
    showOnRight: {
      type: Boolean,
      default: false,
    },
    startExpanded: {
      type: Boolean,
      default: false,
    },
  },
  data() {
    return {
      isExpanded: this.startExpanded,
      accordionId: `${this.company}-${this.ecRole}`.replace(/\s/g, ''),
    };
  },
};
</script>
