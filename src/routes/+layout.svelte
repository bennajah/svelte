<script lang="ts">
  import { page } from "$app/state";
  import { locales, localizeHref } from "$lib/paraglide/runtime";
  import "./layout.css";
  import favicon from "$lib/assets/favicon.svg";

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

<enhanced:img src={favicon} alt="Logo" >
