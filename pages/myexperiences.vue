<template>
  <PageHeader text="My Experiences" />
  <div class="flex flex-col px-4 py-4 tablet:py-8">
    <LookingForWorkCard />
    <ExperienceCardConnecter />
    <template
      v-for="(experience, experience_index) in experiences"
      :key="experience"
    >
      <ExperienceCard
        :company="experience.company"
        :img-src="experience.imgSrc"
        :ec-role="experience.ecRole"
        :start="`${experience.startMonth} ${experience.startYear}`"
        :end="`${experience.endMonth} ${experience.endYear}`"
        :location="experience.location"
        :show-on-right="experience_index % 2 !== 0"
        :start-expanded="experience_index === 0"
      >
        <template v-if="experience.promotions !== undefined">
          <template
            v-for="(promotion, promotion_index) in experience.promotions"
            :key="promotion"
          >
            <PromotionCard
              :ec-role="promotion.ecRole"
              :start="`${promotion.startMonth} ${promotion.startYear}`"
              :end="`${promotion.endMonth} ${promotion.endYear}`"
            >
              <div class="flex flex-col gap-2">
                <p
                  v-for="promotion_body in promotion.body"
                  :key="promotion_body"
                >
                  {{ promotion_body }}
                </p>
              </div>
            </PromotionCard>
            <template
              v-if="promotion_index !== experience.promotions.length - 1"
            >
              <ExperienceCardConnecter />
              <template
                v-if="
                  shouldShowYear(
                    promotion,
                    experience.promotions[promotion_index + 1]
                  )
                "
              >
                <YearBubble :year="promotion.startYear" />
                <ExperienceCardConnecter />
              </template>
            </template>
          </template>
        </template>
        <div class="flex flex-col gap-2" v-else>
          <p v-for="experience_body in experience.body" :key="experience_body">
            {{ experience_body }}
          </p>
        </div>
      </ExperienceCard>
      <template v-if="experience_index !== experiences.length - 1">
        <ExperienceCardConnecter />
        <template
          v-if="shouldShowYear(experience, experiences[experience_index + 1])"
        >
          <YearBubble :year="experience.startYear" />
          <ExperienceCardConnecter />
        </template>
      </template>
    </template>
  </div>
</template>

<script setup>
import ExperienceCardConnecter from '~/components/ExperienceCardConnecter.vue';
import YearBubble from '~/components/YearBubble.vue';

useHead({
  title: 'My Experiences | Lucas Steer',
  meta: [
    {
      name: 'description',
      content:
        'Read about my professional experiences as a Full-Stack Software Engineer!',
    },
  ],
});

const experiences = [
  {
    company: 'Babylist',
    imgSrc: '/logos/BabylistLogo.png',
    ecRole: 'Software Engineer III',
    startMonth: 'March',
    startYear: '2026',
    endMonth: 'November',
    endYear: '2026',
    location: 'Toronto, Ontario, Canada',
    body: [
      `At Babylist, I worked across the stack with technologies like React
        + TypeScript in the web UI, Ruby on Rails + MySQL + Redis in the backend,
        and Objective-C + Swift in iOS. I implemented features using multi-agent
        orchestration and delivered projects in a variety of domains that impacted
        millions of customers.`,
      `I built a backend API which synced cached user data
        to a 3rd party CRM that reduced costs on every transactional SMS sent. To
        protect user privacy, I audited advertising payloads and stripped them of
        PII before they were sent to platform partners. I also launched full-stack
        product features (web + backend + iOS) like "RSVP by QR Code", which created
        a new way for parents to share their Shower invites and increased guest RSVP
        rate by 33%.`,
    ],
  },
  {
    company: 'Jobber',
    imgSrc: '/logos/JobberLogo.png',
    ecRole: 'Software Engineer II',
    startMonth: 'September',
    startYear: '2024',
    endMonth: 'March',
    endYear: '2026',
    location: 'Toronto, Ontario, Canada',
    body: [
      `While at Jobber, I worked as a full-stack engineer with React + TypeScript
        in the frontend, Ruby on Rails in the backend, and GraphQL in the API layer.
        I delivered features that helped Jobber's customers reach their clients, 
        like automation triggers for reviews, campaign segmentation filters, and
        generating email campaigns using AI. My final project with Jobber was to
        architect and lead the development of a recommendation feature which helps ALL
        of Jobber's customers know what to do next to improve their marketing.`,
    ],
  },
  {
    company: 'Avanade',
    imgSrc: '/logos/AvanadeLogo.png',
    ecRole: 'Full-Stack Developer',
    startMonth: 'January',
    startYear: '2020',
    endMonth: 'September',
    endYear: '2024',
    location: 'Toronto, Ontario, Canada',
    promotions: [
      {
        ecRole: 'Consultant',
        startMonth: 'December',
        startYear: '2021',
        endMonth: 'September',
        endYear: '2024',
        body: [
          `In my role as a full-stack developer at the Consultant level, I
            worked as a front-end engineer, a technical architect, a business systems
            analyst, and a data engineer. I used TypeScript and Angular or JavaScript
            and Vue in my frontend projects depending on the client's existing tech
            stack.`,
          `As a technical architect, I was responsible for the deployment
            and administration of a complex distributed system in Azure that made
            use of serverless components, message queues, and NoSQL databases.`,
          `On a
            legacy modernization project I first worked as a business systems analyst
            to reverse engineer the functionality of legacy systems and then as a data
            engineer to implement that functionality in modernized systems using Python
            and Databricks in Azure Data Factory pipelines.`,
        ],
      },
      {
        ecRole: 'Senior Analyst',
        startMonth: 'December',
        startYear: '2020',
        endMonth: 'December',
        endYear: '2021',
        body: [
          `As a Senior Analyst, I worked as the technical lead on a project where
          we used Vue and Tailwind to develop a framework for building SPAs. I
          was promoted to this role before the end of my first year for
          delivering excellent work and having a deep understanding of the
          product. My ability to define technical priorities, delegate tasks,
          and advocate for my team in business discussions resolved the
          project's timeline issues and delivered the next five releases ahead
          of schedule.`,
        ],
      },
      {
        ecRole: 'Analyst',
        startMonth: 'January',
        startYear: '2020',
        endMonth: 'December',
        endYear: '2020',
        body: [
          `At the Analyst level, I worked as a front-end developer working with
          Vue. I started on this role fresh out of the University of Guelph and
          was excited to be able to apply what I'd learned and to learn from
          talented and experienced developers. In addition to feature
          implementation and bug fixes, I also prototyped scripts where
          developers could select a target brand during builds, such that the
          appropriate Tailwind theme and related stylings would be seen in
          deployments.`,
        ],
      },
    ],
  },
  {
    company: 'CAAT Pension Plan',
    imgSrc: '/logos/CAATPensionPlanLogo.png',
    ecRole: 'Software Developer (Summer Student)',
    startMonth: 'May',
    startYear: '2019',
    endMonth: 'August',
    endYear: '2019',
    location: 'Toronto, Ontario, Canada',
    body: [
      `At CAAT Pension Plan, myself and another summer student created the
      first phase of a refresh of the company's intranet using SharePoint. We
      ensured that CAAT employees were a key part of the design process by
      creating and running ideation and requirements gathering sessions. We
      then refined these requirements with key stakeholders and implemented
      them according to industry best practices.`,
    ],
  },
  {
    company: 'CGI',
    imgSrc: '/logos/CGILogo.png',
    ecRole: 'Software Engineer (Co-op)',
    startMonth: 'May',
    startYear: '2018',
    endMonth: 'August',
    endYear: '2018',
    location: 'Markham, Ontario, Canada',
    body: [
      `As a software engineer at CGI I performed technical analyses, code
      reviews, and onboarding of new team members. Using Angular 1.5 I
      implemented tech and user stories as the only dedicated front-end
      developer on a large, cross-functional, and cross-continental team. I
      also created a tailored migration plan from AngularJS 1.5 to 1.6 and a
      proof of concept for unit testing the application (which, at the time,
      was relying primarily on manual testing).`,
    ],
  },
  {
    company: 'Jibestream',
    imgSrc: '/logos/JibestreamLogo.png',
    ecRole: 'Developer (Co-op)',
    startMonth: 'January',
    startYear: '2018',
    endMonth: 'March',
    endYear: '2018',
    location: 'Toronto, Ontario, Canada',
    body: [
      `Jibestream exposed me to modern front-end web development as a co-op
      developer. Using React, Redux, and ES6 JavaScript, I re-engineered an
      existing application to make use of the latest release of Jibestream's
      proprietary SDK. A fellow co-op and I conducted peer reviews of each
      other's work to ensure that it behaved as expected and employed best
      practices.`,
    ],
  },
  {
    company: 'Confederation Freezers',
    imgSrc: '/logos/ConfederationFreezersLogo.png',
    ecRole: 'Application Developer (Co-op)',
    startMonth: 'May',
    startYear: '2017',
    endMonth: 'August',
    endYear: '2017',
    location: 'Brampton, Ontario, Canada',
    body: [
      `Confederation Freezers allowed me to work as a developer for the first
        time and solve real problems for people using software. I helped them
        digitize their existing paper forms to allow for the efficient storage,
        search, and retrieval of key documents for regulatory and audit
        purposes. I also developed a CRUD app using SQL, PHP, and vanilla
        front-end technologies as a proof of concept for a storage and search
        tool for WHMIS documentation.`,
    ],
  },
  {
    company: 'eSentire',
    imgSrc: '/logos/eSentireLogo.png',
    ecRole: 'Technical Writer (Co-op)',
    startMonth: 'May',
    startYear: '2016',
    endMonth: 'December',
    endYear: '2016',
    location: 'Cambridge, Ontario, Canada',
    body: [
      `As a technical writer at eSentire I was responsible for translating the
        work of developers and other technical resources into clear and tangible
        benefits for end users. I was responsible for constructing, refining,
        and maintaining internal and external documentation for a variety of
        audiences and use cases. This co-op position started my career in the
        technology industry and I was grateful to have gained a broader
        perspective on the software development lifecycle as a non-developer in
        my time at eSentire.`,
    ],
  },
];

function shouldShowYear(newerExperience, olderExperience) {
  return (
    newerExperience.startYear != olderExperience.endYear ||
    olderExperience.startYear != olderExperience.endYear
  );
}
</script>
