<script>
  const {
    text,
    href=null,
    img_src = null,
    color = "black"
  } = $props(); 
</script>

<a class="button button--{color}" {href}>
  {#if img_src}
    <img class="icon" src="{img_src}" alt=""/>
  {/if}
  <span class="button-text">{text}</span>
</a>

<style>
  .button {
    display: flex;
    width: fit-content;
    padding: var(--space-2) var(--space-4);
    border-radius: var(--radius-l);
    font-size: var(--font-size-button);
    font-weight: 500;
    transition: 0.25s ease-in-out;
    cursor: pointer;
    align-items: center;
    text-wrap: nowrap;
    gap: var(--space-2);
  }

  .button--black {
    background-color: var(--color-button);
    color: var(--color-text-inverted);
  }

  .button--black:hover {
    background-color: var(--color-button-hovered);
  }

  .button--white {
    background-color: var(--color-bg-primary);
    color: var(--color-text-primary);
    border: 1px solid var(--color-stroke);
  }

  .button--white:hover {
    background-color: var(--color-bg-secondary);
  }

  .icon {
    height: 1.8rem;
    width: 1.8rem;
    object-fit: contain;
  }
</style>