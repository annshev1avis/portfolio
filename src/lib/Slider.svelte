<script>
  const { images } = $props();

  let current = $state(0);

  function prev() {
    current = (current - 1 + images.length) % images.length;
  }

  function next () {
    current = (current + 1) % images.length;
  }
</script>

<div class="slider">
  <button class="button button-prev" aria-label="Предыдущее изображение" onclick={prev}>
  </button>
  <img class="image" src={images[current]} alt="Скриншот проекта"/>
  <button class="button button-next" aria-label="Следующее изображение" onclick={next}>
  </button>
</div>

<style>
  .slider {
    width: 100%;
    aspect-ratio: 9 / 3;
    position: relative;
  }

  .image {
    height: 100%;

    border-radius: var(--radius-s);
    object-fit: cover;
    object-position: top;
  }

  .button {
    width: 2rem;
    aspect-ratio: 1 / 1;
    padding: var(--space-3);
    background-color: var(--color-bg-secondary);
    background-size: cover;
    border-radius: 50%;
    position: absolute;
    top: 50%;
    transition: 0.25s ease-in-out;
  }

  .button:hover {
    background-color: var(--color-bg-primary);
  }

  .button-prev {
    background-image: url("/images/arrow-prev.svg");
    left: 8px;
  }

  .button-next {
    background-image: url("/images/arrow-next.svg");
    right: 8px;
  }

  @media (width < 500px) {
    .slider {
      aspect-ratio: 4 / 3;
    }
  }
</style>