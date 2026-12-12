<script setup>

import Header from "./components/Header.vue";
import Footer from "./components/Footer.vue";
import YoutubePlayer from "./components/media/YoutubePlayer.vue";
import RaiseNowButton from "./components/buttons/RaiseNowButton.vue";
import ProjectItemCard from "./components/ProjectItemCard.vue";
import TeamMemberCard from "./components/TeamMemberCard.vue";
import KeyStatementsCard from "./components/KeyStatementsCard.vue";

// GSAP smooth scrolling
import { onMounted } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
import { ScrollSmoother } from 'gsap/ScrollSmoother'

gsap.registerPlugin(ScrollTrigger, ScrollSmoother)

onMounted(() => {
  const smoother = ScrollSmoother.create({
    wrapper: '#smooth-wrapper',
    content: '#smooth-content',
    smooth: 0.7,
    effects: true,
    smoothTouch: 0.5
  })

  ScrollTrigger.refresh()
})

</script>

<!-- GLOBAL VALUES
            Desktop | Tablet | Phone
main-title:   7xl   |   7xl  |  4xl
padding:       15   |    15  |   5
-->


<template>
  <div id="smooth-wrapper">

    <!-- Header bar of the site -->
    <Header id="header"/>

    <div id="smooth-content">

      <div class="min-h-screen bg-zinc-50 text-text-strong font-jakarta">

        <!-- Website Hero -->
        <section id="hero">
          <img
              src="/hero-1500.webp"
              srcset="
                /hero-800.webp 800w,
                /hero-1500.webp 1500w,
                /hero-2500.webp 2500w
              "
              sizes="100vw"
              alt="The Mulenga Farm"
              loading="lazy"
              class="w-full max-h-[35vh] object-cover"
          >
        </section>

        <!-- We are expanding -->
        <section class="max-w-content mx-auto pl-5 pr-5 md:pl-15 md:pr-15 pt-15 pb-10">
          <h1 class="text-4xl md:text-7xl font-semibold tracking-wide text-text-strong text-center md:text-left">We are expanding</h1>
        </section>

        <!-- Fundraising Video -->
        <section class="max-w-content mx-auto pl-5 pr-5 md:pl-15 md:pr-15 pt-5 pb-5">
          <YoutubePlayer
              thumbnail="/2026/fundraising-2027.webp"
              title="Fundraising 2027"
              id="GVDLbqikWNU"
              duration="4:56"
              width="100%"
              height="400px"
              yShift="center 40%"
          />

        </section>

        <!-- Fundraising 2027 -->
        <section class="max-w-content mx-auto pl-5 pr-5 md:pl-15 md:pr-15 pt-0 pb-5">

          <p class="text-base text-text-midd leading-8 text-justify md:text-left pt-5">
            Our trees are growing big and need to be planted. Thanks to your help and contributions, we were able to purchase farmland (5 hectares) close to our Community Training Centre.
            To start our plantations in 2027, we need to:
          </p>

          <ul class="list-disc list-inside text-base text-text-midd leading-6 pl-4 pt-4">
            <li>Clear the land (CHF 900)</li>
            <li>Fence the land for security (CHF 1 600)</li>
            <li>Install a borehole for irrigation (CHF 1 000)</li>
          </ul>

          <p class="text-base text-text-midd font-bold leading-8 pt-6">
            Together with your help in 2026, we were able to:
          </p>

          <ul class="list-disc list-inside text-base text-text-midd leading-6 pl-4 pt-2">
            <li>Strengthen our partnerships with local schools and churches, providing training materials</li>
            <li>Donate part of our harvest to people in need</li>
            <li>Improve and secure our water supply</li>
            <li>Expand our tree nursery</li>
            <li>
              Expand our collaboration with local secondary schools and churches by
              providing training and the necessary educational materials</li>
            <li>Continue developing our legal structures in Zambia, including obtaining
              NGO status to enable us to operate as a farm and purchase land</li>
          </ul>

          <p class="text-base text-center md:text-left md:text-xl font-bold text-text-strong leading-8 pt-6">
            Join us in our efforts to build a more generous and sustainable future through the MulengaFarm in Ndola, Zambia!
          </p>
        </section>

        <!-- Support section -->
        <section id="support" class="max-w-content mx-auto pl-5 pr-5 md:pl-15 md:pr-15 pt-10 md:pt-10 scroll-mt-15 pb-5">
          <h2 class="text-4xl md:text-7xl font-semibold text-center md:text-left pt-0 pb-10">Support Us</h2>

          <div class="flex flex-row max-[1024px]:flex-col gap-5 h-full">

            <!--
              Twint
            -->
            <div class="border border-border-default flex-1 p-5 transition-all duration-300 hover:border-border-hover">
              <h3 class="mb-4 text-xl font-bold tracking-wider text-black text-center md:text-start">
                Support us via Twint
              </h3>

              <!--
                QR Code
              -->
              <div class="flex justify-center md:justify-start">
                <div class="p-5" >
                  <img src="/qrcode-twint.webp" alt="Twint QR Code" class="h-31 w-31 object-contain select-none"/>
                </div>
              </div>
            </div>

            <!--
              Bank Details
            -->
            <div class="border border-border-default flex-1 p-5 transition-all duration-300 hover:border-border-hover">
              <h3 class="mb-4 text-xl font-bold tracking-wider text-black text-center md:text-start">
                Bank Transfer
              </h3>

              <div class="flex flex-row">

                <!--
                  QR Code
                -->
                <div class="flex-1 flex items-center max-w-40">
                  <img src="/qrc-bank.webp" alt="Donation QR Code" class="h-31 w-31 object-contain select-none"/>
                </div>

                <!--
                  Details
                -->
                <div class="flex-1 -translate-x-5">
                  <div class="space-y-2 text-sm text-zinc-700">
                    <p>
                      <b>IBAN:</b> CH34 0076 9440 8377 7200 1
                    </p>
                    <p>
                      <b>BANK:</b> BLKBCH22
                    </p>
                    <p>
                      <b>Clearing Nr:</b> 769
                    </p>
                    <p>
                      <b>Street:</b> Reinacherstrasse 126
                    </p>
                    <p>
                      <b>City:</b> Basel, CH-4053
                    </p>
                  </div>
                </div>
              </div>
            </div>

            <!--
              Donate Raise Now
            -->
            <div class="border border-border-default flex-1 p-5 transition-all duration-300 hover:border-border-hover">

              <div class="flex flex-col justify-between ">
                <h3 class="mb-4 text-xl font-bold tracking-wider text-black text-center md:text-start">
                  Support us via RaiseNow
                </h3>

                <p class="mb-5 text-sm md:text-base text-zinc-700 leading-relaxed text-center md:text-start">
                  RaiseNow is a digital fundraising platform that helps nonprofits collect donations, manage donor engagement, and process online payments efficiently.
                </p>
              </div>

              <div class="mt-auto flex justify-center md:justify-start">
                <RaiseNowButton />
              </div>

            </div>

          </div>
        </section>

        <!-- Our Mission section -->
        <section id="our-mission" class="max-w-content mx-auto pl-5 pr-5 md:pl-15 md:pr-15 pt-15 pb-0">
          <div class="grid grid-cols-1 lg:grid-cols-3 items-start">

            <div class="lg:col-span-2 space-y-4 ">
              <h1 class="text-4xl md:text-7xl font-semibold tracking-wide text-text-strong text-center md:text-left">Our Mission</h1>

              <p class="text-base text-text-midd leading-8 text-justify md:text-left pt-5">
                TheMulengaFarm is becoming a commercial farm in Ndola, Zambia, cultivating sustainable agriculture by providing skills training and future employment opportunities for rural communities.<br>
                Our vision is to empower youth and vulnerable people and found an orphanage sustained by our farming activities.<br>
                We operate regenerative and sustainable citrus and crop farming and operate teaching activities at our Community Training Center in Ndola.<br>
                By doing so, we promote rural agricultural development, improve food security and diversification, and combat climate change by actively working against deforestation.<br>
                Our mission is not only to cultivate crops and trees, but also to generate hope, create future perspectives, especially among the youth, and, by doing so, share the love of God. We look forward to seeing the agricultural sector in Zambia change.<br>
              </p>
            </div>

            <div class="space-y-3 flex flex-col justify-center pt-5 max-[1024px]:hidden">
              <div class="overflow-hidden">
                <img
                    src="/logo-500.webp"
                    alt=""
                    class="w-full h-auto max-w-82.75 mx-auto"
                />

              </div>

              <h3 class="text-sm font-bold uppercase tracking-widest text-[#A88058] text-center">
                THE MULENGA PROJECT<br>
                FARMING GOD'S WAY
              </h3>
            </div>
          </div>

          <div class="pt-6 md:pt-7 leading-8 text-text-midd text-justify">
            <p>
              <b>TheMulengaFarm (NGO)</b> is a Zambia-based NGO operating farming activities (tree nursery and fields) and teaching programs at our Community Training Center in the neighborhoods of Ndola.<br>
              <b>TheMulengaFarm (ORG)</b> is a Swiss-based registered NGO that funds and supports the work of TheMulengaFarm in Ndola, Zambia.
            </p>
          </div>
        </section>

        <!-- Key Statements -->
        <section class="max-w-content mx-auto pl-10 pr-10 pt-15 pb-5 md:pl-25 md:pr-25 md:pb-5">
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
            <KeyStatementsCard
                number="1"
                title="Sustainable Agriculture"
                text="To promote sustainable and regenerative agriculture, mainly through citrus and crop farming in Zambia."
            />

            <KeyStatementsCard
                number="2"
                title="Knowledge & Empowerment"
                text="To promote knowledge transfer, skills training and community empowerment to support vulnerable communities, including youth and orphans."
            />

            <KeyStatementsCard
                number="3"
                title="Food Security & Rural Development"
                text="To support food security and rural development by establishing agricultural infrastructure and demonstration farms."
            />

            <KeyStatementsCard
                number="4"
                title="Environmental Protection"
                text="To promote environmental protection and prevent deforestation."
            />
          </div>
        </section>

        <!-- Our Vision Video -->
        <section class="max-w-content mx-auto pl-5 pr-5 md:pl-15 md:pr-15 pt-15 pb-5">
          <YoutubePlayer
              thumbnail="/2026/video-2026.webp"
              title="Our vision"
              id="Qw5jPGlF6hE"
              duration="2:00"
              width="100%"
              height="400px"
          />
        </section>

        <!-- Photos -->
        <section class="max-w-content mx-auto pl-5 pr-5 md:pl-15 md:pr-15 pt-10 pb-5">

          <h1 class="text-4xl md:text-7xl font-semibold tracking-wide text-text-strong text-center md:text-left pt-5 pb-10">
            Some impressions
          </h1>

          <div class="grid grid-col-1 md:grid-cols-2 gap-4 lg:gap-7">
            <img
              src="/2026/jameson_teaching_2_1500.webp"
              alt="Jameson Teaching"
              loading="lazy"
              class="w-full h-80 lg:h-160 min-w-0 min-h-0 object-cover saturate-[1.1]"
            >
            <img
                src="/2026/guy_learning.webp"
                alt="Jameson Teaching"
                loading="lazy"
                class="w-full h-80 lg:h-160 min-w-0 min-h-0 object-cover saturate-[1.1]"
            >
          </div>

          <img
            src="/2026/jameson_teaching_1_1500.webp"
            srcset="
                /2026/jameson_teaching_1_800.webp 800w,
                /2026/jameson_teaching_1_1500.webp 1500w,
                /2026/jameson_teaching_1_2500.webp 2500w
              "
            sizes="(max-width: 1024px) 100vw, 50vw"
            alt="Jameson Teaching"
            loading="lazy"
            class="w-full h-80 lg:h-160 min-w-0 min-h-0 object-cover saturate-[1.2] pt-4 lg:pt-7"
          >
        </section>

        <!-- Timeline -->
        <section class="max-w-content mx-auto pl-5 pr-5 pt-10 md:pt-15 pb-5 md:pl-15 md:pr-15">
          <h2 class="text-4xl md:text-7xl font-semibold text-center md:text-left pb-10">Project Timeline</h2>

          <p class="text-base text-text-midd leading-8 text-justify pt-5 pb-5 hidden lg:block">
            Since 2018, The Mulenga Farm has grown into a community-focused initiative in Ndola, Zambia.
            From citrus farming and poultry to education to water access, we try to tackle the main challenges rural communities in Ndola are facing, such as corrupt seed policies, soil degradation and unemployment.
            Our main goals include establishing a community training centre, a commercial farm, an orphanage, and developing export and tourism opportunities.
          </p>

          <img
            src="/timeline.svg"
            alt="Timeline"
            loading="lazy"
            class="w-full object-cover hidden lg:block"
          >

          <div class="block lg:hidden">
            <div class="grid grid-cols-[1fr_16px_1fr]">

              <!-- 2019 -->
              <div class="text-accent text-end pr-3 leading-3.5 h-4">
                2019
              </div>

              <div class="w-4 h-4 border-2 border-accent rounded-full"></div>

              <div class="text-start pl-3">
              </div>

              <div class="text-text-soft text-end pr-3 pt-1 text-xs">
                First meeting between Lionel and Jameson in Ndola
              </div>

              <div class="w-0.5 bg-accent mx-auto pb-10"></div>

              <div class="text-start pl-3">
              </div>

              <!-- 2022 -->
              <div class="text-end pr-3">
              </div>

              <div class="w-4 h-4 border-2 border-accent rounded-full"></div>

              <div class="text-accent text-start pl-3 leading-3.5 h-4">
                2022
              </div>

              <div class="text-end pr-3">
              </div>

              <div class="w-0.5 bg-accent mx-auto pb-10"></div>

              <div class="text-text-soft text-start pl-3 pt-1 text-xs">
                Citrus Tree Plantation and Poultry in Jameson’s Aunt’s Backyard
              </div>

              <!-- 2024 -->
              <div class="text-accent text-end pr-3 leading-3.5 h-4">
                2024
              </div>

              <div class="w-4 h-4 border-2 border-accent rounded-full"></div>

              <div class="text-start pl-3">
              </div>

              <div class="text-text-soft text-end pr-3 pt-1 text-xs">
                Second Meeting<br>
                Building of the Community Training Center<br>
                Planting of 1500 Citrus and Avocado Trees, and 50 Chickens
              </div>

              <div class="w-0.5 bg-accent mx-auto pb-10"></div>

              <div class="text-start pl-3">
              </div>

              <!-- 2026 -->
              <div class="text-end pr-3">
              </div>

              <div class="w-4 h-4 border-2 border-accent rounded-full"></div>

              <div class="text-accent text-start pl-3 leading-3.5 h-4">
                2026
              </div>

              <div class="text-end pr-3">
              </div>

              <div class="w-0.5 bg-accent mx-auto pb-10"></div>

              <div class="text-text-soft text-start pl-3 pt-1 text-xs">
                Third Meeting<br>
                Opening of the School and Training Classes<br>
                Establishment of the legal structures of the Mulenga Farm NGO in Zambia<br>
              </div>

              <!-- 2028 -->
              <div class="text-accent text-end pr-3 leading-3.5 h-4">
                2028
              </div>

              <div class="w-4 h-4 border-2 border-accent rounded-full"></div>

              <div class="text-start pl-3">
              </div>

              <div class="text-text-soft text-end pr-3 pt-1 text-xs">
                Establishment of a Commercial Farm with 5-10 hectares of land
              </div>

              <div class="w-0.5 bg-accent mx-auto pb-10"></div>

              <div class="text-start pl-3">
              </div>

              <!-- 2035 -->
              <div class="text-end pr-3">
              </div>

              <div class="w-4 h-4 border-2 border-accent rounded-full"></div>

              <div class="text-accent text-start pl-3 leading-3.5 h-4">
                2035
              </div>

              <div class="text-end pr-3">
              </div>

              <div class="w-0.5 bg-accent mx-auto pb-10"></div>

              <div class="text-text-soft text-start pl-3 pt-1 text-xs">
                Establishment of an orphanage
              </div>

            <!-- Future -->
              <div class="text-accent text-end pr-3 leading-3.5 h-4">
                Future
              </div>

              <div class="w-4 h-4 border-2 border-accent rounded-full"></div>

              <div class="text-start pl-3">
              </div>

              <div class="text-text-soft text-end pr-3 pt-1 pb-4 text-xs">
                Export and Tourisme
              </div>

              <div class="w-0.5 bg-accent mx-auto pb-10"></div>

              <div class="text-start pl-3">
              </div>

              <!-- Arrow -->
              <div></div>

              <div class="w-4 h-4 border-r-2 border-b-2 border-accent rotate-45 -translate-y-2"></div>

              <div></div>
            </div>

          </div>
        </section>

        <!-- Current Projects and Founding -->
        <section id="current-projects" class="max-w-content mx-auto pl-5 pr-5 md:pl-15 md:pr-15">
          <h2 class="text-4xl md:text-7xl font-semibold text-center md:text-left pt-5 pb-10 md:pt-15">Current Projects</h2>

          <div class="grid grid-cols-1 gap-5 lg:grid-cols-2">
            <ProjectItemCard
                title="Farmland Preparations"
                description="Irrigation, fencing and buildings."
                :current="0"
                :goal="10000"
            />

            <ProjectItemCard
                title="Water Storage Tank"
                description="5,000L tank to prevent water shortages."
                :current="0"
                :goal="500"
            />

            <ProjectItemCard
                title="Farming Materials"
                description="Fertilizer and essential farming equipment."
                :current="120"
                :goal="200"
            />

            <ProjectItemCard
                title="School Materials"
                description="Materials to support sponsored students."
                :current="40"
                :goal="50"
            />

            <ProjectItemCard
                title="Youth Microloans"
                description="Targeted microloans to empower young people."
                :current="450"
                :goal="500"
            />

            <ProjectItemCard
                title="Government Water Connection"
                description="Water connection for the community, completed in 2025."
                :current="800"
                :goal="800"
            />

            <ProjectItemCard
                title="Community training center"
                description="Three classrooms, an office, bathrooms and wastewater treatment, completed in 2025."
                :current="15000"
                :goal="15000"
            />

            <ProjectItemCard
                title="Water Well & Pump"
                description="Open water well with a water pump, completed in 2026."
                :current="1800"
                :goal="1800"
            />

          </div>
        </section>

        <!-- Meet the Team -->
        <section id="team" class="max-w-content mx-auto pl-5 pr-5 md:pl-15 md:pr-15 pt-10 md:pt-15">
          <h2 class="text-4xl md:text-7xl font-semibold text-center md:text-left pt-0 pb-10">Meet the Team</h2>

          <div class="flex justify-center">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8 w-full">

              <TeamMemberCard
                  imgSrc="/team/portrait-jameson.webp"
                  name="Jameson"
                  func="Founder, Director"
                  loc="NDOLA, ZAMBIA"
                  desc="I’m passionate about my sustainable farming career, and I love transforming communities, especially supporting less privileged people in society through skills and training. I have a calling in farming, and I look forward to establishing God’s kingdom through farming God’s way. I believe that if we take care of nature, nature will take care of us."
              />

              <TeamMemberCard
                  imgSrc="/team/portrait-lionel.webp"
                  name="Lionel"
                  func="Founder, Networking"
                  loc="BASEL, SWITZERLAND"
                  desc="I look forward to seeing our culture and society develop into a more human-centered future, where sense, solidarity, communion, and beauty form its core. I enjoy to see the love of God made practical, starting from the ground up with a shift in agriculture."
              />

              <TeamMemberCard
                  imgSrc="/team/portrait-raphael.webp"
                  name="Raphael"
                  func="IT, Media"
                  loc="BASEL, SWITZERLAND"
                  desc="I’m passionate about technology and software development, and I love using my skills to help people and communities. Above all, I want to serve God and others through my work, putting my faith into action and sharing God’s love in practical ways."
              />

              <TeamMemberCard
                  imgSrc="/team/portrait-louis.webp"
                  name="Louis"
                  func="Media, Architect"
                  loc="STRASBOURG, FRANCE"
                  desc=""
              />

              <TeamMemberCard
                  imgSrc="/team/portrait-sebastian.webp"
                  name="Sebastian"
                  func="Finances"
                  loc="ZÜRICH, SWITZERLAND"
                  desc=""
              />

              <TeamMemberCard
                  imgSrc="/team/portrait-francois.webp"
                  name="Francois"
                  func="Landscape Architect"
                  loc="ALSACE, FRANCE"
                  desc=""
              />

            </div>
          </div>
        </section>



        <!-- Blog -->
        <div class="max-w-content mx-auto px-5 md:max-w-none md:px-0 md:pt-10">
          <picture>
            <img
                src="/blog/blog-start.webp"
                alt="Lionel and Jameson"
                loading="lazy"
                class="w-full max-h-200 object-cover"
            />
          </picture>
        </div>

        <h2 class="text-4xl md:text-7xl font-semibold text-center pb-5 md:pb-5 pt-7 md:pt-25">
          Stories & Updates
        </h2>


        <!-- Update 2025 -->
        <section id="latest-update" class="max-w-content mx-auto pl-5 pr-5 md:pl-15 md:pr-15 md:pt-5">

        </section>

        <section id="latest-update" class="max-w-content mx-auto pl-5 pr-5 md:pl-15 md:pr-15 pt-3 md:pt-10">
          <YoutubePlayer
              thumbnail="/video/banner-2025-christmas.webp"
              title="Update 2025"
              id="75ftg_fsrLQ"
              duration="3:00"
              width="100%"
              height="400px"
          />

          <h2 class="text-lg md:text-2xl text-center md:text-left font-semibold text-text-strong pt-5 md:pt-10 pb-5">
            Infrastructure Development and Agricultural Expansion Progress
          </h2>

          <ul class="list-disc pl-5 text-text-soft text-sm md:text-base">
            <li>Expansion of water system, including setup for irrigation</li>
            <li>Sanitation system connected</li>
            <li>Ongoing planting of fruit trees (citrus, avocados, bananas)</li>
            <li>Preparation for expansion to larger farmland</li>
            <li>Legal procedures for NGO structures in Zambia</li>
          </ul>

          <h2 class="text-lg md:text-2xl text-center md:text-left font-semibold text-text-strong pt-10 md:pt-15 pb-10">
            What others say about us
          </h2>

          <div class="flex justify-center">
            <a
                href="https://www.rapp.ch/de/stories/auf-mission-eine-vision"
                target="_blank"
                rel="noopener noreferrer"
                class="flex flex-col items-center gap-3"
            >
              <img
                  src="/2026/rapp-logo-black.svg"
                  alt="Rapp AG Logo"
                  class="h-12 w-auto"
              >
              <p class="text-sm text-center text-text-soft">
                https://www.rapp.ch/de/stories/auf-mission-eine-vision
              </p>
            </a>
          </div>

        </section>

        <div class="max-w-content mx-auto px-5 pt-10 md:max-w-none md:px-0 md:pt-10 md:translate-y-7">
          <picture>
            <source
                media="(max-width: 640px)"
                srcset="/farm-peoples-800.webp"
            />

            <source
                media="(max-width: 1024px)"
                srcset="/farm-peoples-1500.webp"
            />

            <img
                src="/farm-peoples-2500.webp"
                alt="Farm and Peoples"
                loading="lazy"
                class="w-full max-h-300 object-cover"
            />
          </picture>
        </div>

        <br>

        <Footer />

      </div>
    </div>
  </div>
</template>