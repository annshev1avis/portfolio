<script>
  let { name, image_src } = $props();
</script>

<div class="pill">
  <img class="icon" src={image_src} alt=""/>
  <span class="title">{name}</span>
</div>

<style>
  .pill {
    display: flex;
    flex-direction: row;
    gap: var(--space-1);
    padding: var(--space-1) var(--space-3);
    background-color: var(--color-bg-secondary);
    border-radius: var(--radius-l);
    align-items: center;
  }

  .icon {
    height: 75%;
    aspect-ratio: 1 / 1;
  }

  .title {
    font-family: var(--font-family-mono);
    font-size: var(--font-size-small);
  }
</style>