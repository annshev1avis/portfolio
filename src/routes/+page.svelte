<script>
  import Button from '$lib/Button.svelte';
  import ExperienceCard from '$lib/ExperienceCard.svelte';
  import Pill from '$lib/Pill.svelte';
  import ProjectCard from '$lib/ProjectCard.svelte';
  import ProjectModal from '$lib/ProjectModal.svelte';
  
  let { data } = $props();

  let selectedProject = $state(null);

  function openProjectModal(project) {
    selectedProject = project;
  }

  function closeProjectModal() {
    selectedProject = null;
  }
</script>

<main>
  <section class="container section">
    <img class="avatar" src="/images/me.jpg" alt="Моя фотография"/>
    <h2 class="title-h1">Привет! Я <span class="accent-text">Аня Шевченко</span></h2>
    <p class="text">Backend-разработчик, создающий веб-приложения на Django/FastAPI 🚀</p>
    <div class="about-me-buttons">
      <Button text="Резюме" href="/CV.pdf" img_src="/images/file-icon.svg" color="black"/>
      <Button text="Написать" href="#contacts" img_src="/images/mail-icon.svg" color="white"/>
    </div>
  </section>

  <section class="container section">
    <h2 class="title-h2">СТЭК</h2>
    <p class="text">Технологии которые я использую в работе:</p>
    <div class="stack-list">
      {#each data.technologies as tech}
        <Pill name={tech.name} image_src={tech.img}/>
      {/each}
    </div>
  </section>

  <!-- <section class="container section">
    <h2 class="title-h2">ОПЫТ РАБОТЫ</h2>
    <p class="text">Где я работала:</p>
    <div class="experience-list">
      {#each data.experience as experience}
        <ExperienceCard experience={experience}/>
      {/each}
    </div>
  </section> -->

  <section class="container section">
    <h2 class="title-h2">ПРОЕКТЫ</h2>
    <div class="projects-list">
      {#each data.projects as project}
        <ProjectCard
        project={project}
        {openProjectModal}/>
      {/each}
    </div>
  </section>

  <section class="container section" id="contacts">
    <h2 class="title-h2">КОНТАКТЫ</h2>
    <p class="text">
      Со мной можно связаться в Telegram
      <a class="text contact-link" href="https://t.me/HellooDarling">@HellooDarling</a>
      или по электронной почте
      <span class="text contact-link">annshev1220@gmail.com</span>
    </p>
  </section>
</main>

{#if selectedProject}
  <ProjectModal
  project={selectedProject}
  {closeProjectModal}/>
{/if}

<style>
  .section {
    margin-bottom: 4rem;
    display: flex;
    flex-direction: column;
    gap: var(--space-4);
  }

  .avatar {
    width: 100px;
    aspect-ratio: 1 / 1;
    border-radius: 50%;
    object-fit: cover;
  }

  .accent-text {
    color: var(--yellow);
    text-decoration: underline;
    text-underline-offset: 5px;
    text-decoration-color: var(--yellow);
  }

  .about-me-buttons {
    display: flex;
    flex-direction: row;
    gap: var(--space-2);
  }

  .stack-list {
    display: flex;
    flex-direction: row;
    flex-wrap: wrap;
    gap: var(--space-4);
  }

  .projects-list {
    width: 100%;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: var(--space-3);
  }

  .contact-link {
    color: var(--color-text-primary);
    font-weight: 600;
    text-decoration: underline;
    text-underline-offset: 5px;
    text-decoration-color: var(--yellow);
  }

  @media (width < 800px) {
    .projects-list {
      grid-template-columns: 1fr;
    }
  }
</style>