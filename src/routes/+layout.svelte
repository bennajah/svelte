<script lang="ts">
  import { page } from "$app/state";
  import favicon from "$lib/assets/favicon.svg";
  import { locales, localizeHref } from "$lib/paraglide/runtime";
  import "./layout.css";

  let { children } = $props();
</script>

<svelte:head> <link rel="icon" href={favicon}> </svelte:head>

{@render children()}
<nav class="locale-switcher" aria-label="Languages">
  {#each locales as locale}
    <a href={localizeHref(page.url.pathname, { locale })} data-sveltekit-reload>
      {locale}
    </a>
  {/each}
</nav>
