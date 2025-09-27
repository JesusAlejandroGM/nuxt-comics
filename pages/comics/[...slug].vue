<!-- pages/comics/[...slug].vue -->
<template>
  <div class="container">
    <HeaderView />
    <div class="row">
      <ContentDoc v-slot="{ doc }">
        <div class="three columns">
          <img 
            class="u-max-full-width" 
            :src="doc.image ? '/images/' + doc.image : '/images/default.png'" 
            :alt="doc.title || 'Comic cover'" 
          />
        </div>

        <div class="six columns">
          <h4>{{ doc.title }}</h4>

          <p v-if="doc.illustrator && doc.IllustratorId">
            Illustrated by: 
            <NuxtLink :to="'/illustrators/' + doc.IllustratorId">
              {{ doc.illustrator }}
            </NuxtLink>
          </p>

          <p>
            <span v-if="doc.genre">Genre: {{ doc.genre }}<br /></span>
            <span v-if="doc.chapters">Chapters: {{ doc.chapters }}<br /></span>
            <span v-if="doc.format">Format: {{ doc.format }}<br /></span>
            <span v-if="doc.year">Year: {{ doc.year }}</span>
          </p>

          <p v-if="doc.character && doc.character.length">
            Main characters:
            <span v-for="(char, index) in doc.character" :key="doc.characterId[index]">
              <NuxtLink :to="'/characters/' + doc.characterId[index]">
                {{ char }}
              </NuxtLink>
              <span v-if="index < doc.character.length - 1">, </span>
            </span>
          </p>

          <h5>Synopsis</h5>
          <ContentRenderer :value="doc" />
        </div>

        <div class="two columns"></div>
      </ContentDoc>
    </div>
    <FooterView />
  </div>
</template>
