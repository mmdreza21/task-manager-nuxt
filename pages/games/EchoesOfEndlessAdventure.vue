<script setup lang="ts">
import GamePage from "~/components/games/GamePage.vue";

useHead({
  title: "Echoes of Endless Adventure",
  titleTemplate: "%s | TaskForge Games",
  meta: [
    {
      name: "description",
      content:
        "Explore four regions, collect weapons, upgrade your hero at camp, and defeat the Vampire Lord in this Unity action-adventure.",
    },
  ],
});
</script>

<template>
  <div>
    <GamePage
      title="Echoes of Endless Adventure"
      build-path="/EchoesOfEndlessAdventure/Build"
      loader-file="EchoesOfEndlessAdventure.loader.js"
      data-file="EchoesOfEndlessAdventure.data.br"
      framework-file="EchoesOfEndlessAdventure.framework.js.br"
      code-file="EchoesOfEndlessAdventure.wasm.br"
      streaming-assets-path="/EchoesOfEndlessAdventure/StreamingAssets"
      product-name="Echoes of Endless Adventure"
      width="960"
      height="600"
    />
    <section class="adventure-controls" aria-label="Game controls" lang="en" dir="ltr">
      <h2>Bring back the dawn</h2>
      <p>Explore four regions, collect weapons and coins, and defeat the Vampire Lord.</p>
      <p>
        WASD / arrows: move · Mouse: aim · Left click / Enter: attack · Space: dash ·
        1–4 / wheel: weapon · C: walk · B: camp · Esc: pause · F5: save · F9: load
      </p>
      <p>
        Click the game to focus the keyboard. Use the pause menu to save if your browser
        reserves F5. Checkpoints save when entering an area. Progress is stored in this
        browser; clearing site data removes it. Desktop keyboard and mouse recommended.
      </p>
      <p>Created by Mohamad Reza Javadi. Pixel art includes assets by Anokolisa.</p>
    </section>
  </div>
</template>

<style scoped>
.adventure-controls {
  padding: 24px;
  background: #1a1a1a;
  color: #ddd;
  text-align: center;
}
.adventure-controls p {
  max-width: 900px;
  margin: 12px auto 0;
  line-height: 1.7;
}
</style>
