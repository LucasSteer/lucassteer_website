<template>
  <template v-if="experience_index !== experiences.length - 1">
    <ExperienceCardConnecter />
    <template
      v-if="
        shouldShowYear(
          experiences[experience_index],
          experiences[experience_index + 1]
        )
      "
    >
      <YearBubble :year="experiences[experience_index].startYear" />
      <ExperienceCardConnecter />
    </template>
  </template>
</template>

<script>
export default {
  name: 'ExperienceTransition',
  props: {
    experience_index: {
      type: Number,
      required: true,
    },
    experiences: {
      type: Object,
      required: true,
    },
  },
  methods: {
    shouldShowYear(newerExperience, olderExperience) {
      return (
        newerExperience.startYear != olderExperience.endYear ||
        olderExperience.startYear != olderExperience.endYear
      );
    },
  },
};
</script>
