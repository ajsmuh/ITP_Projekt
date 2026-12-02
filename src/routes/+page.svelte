
<script>
    import Configurator from '#lib/components/Configurator.svelte';
</script>

<svelte:head>
    <title>Piano Studio | 3D Configurator</title>
    <meta
        name="description"
        content="Design and customize your own piano in 3D."
    />
</svelte:head>

<header>
    <div class="logo">PIANO STUDIO</div>

    <nav>
        <a href="#home">Home</a>
        <a href="#configurator">Configurator</a>
        <a href="#about">About</a>
    </nav>
</header>

<main>
    <section class="hero" id="home">
        <p class="subtitle">DESIGNED FOR YOUR SOUND</p>

        <h1>Your Piano.<br />Your Design.</h1>

        <p>
            Discover your perfect piano. Customize its
            appearance, explore every detail and create
            an instrument that reflects your style.
        </p>

        <a href="#configurator" class="cta">
            Customize your piano
        </a>
    </section>

    <section id="configurator">
        <div class="section-heading">
            <p>INTERACTIVE EXPERIENCE</p>
            <h2>Build Your Piano</h2>
            <span>
                Explore the model and customize its details.
            </span>
        </div>

        <Configurator />
    </section>

    <section class="about" id="about">
        <h2>Crafted with precision.</h2>
        <p>
            Explore the details of our piano model through
            an interactive 3D experience.
        </p>
    </section>
</main>

<footer>
    PIANO STUDIO · 3D PRODUCT CONFIGURATOR
</footer>

<style>
    :global(html) {
        scroll-behavior: smooth;
    }

    :global(body) {
        margin: 0;
        font-family: Arial, sans-serif;
        color: #25221f;
        background: #f8f6f2;
    }

    header {
        height: 75px;
        padding: 0 6%;
        display: flex;
        align-items: center;
        justify-content: space-between;
        border-bottom: 1px solid #e5e0d8;
    }

    .logo {
        font-weight: bold;
        letter-spacing: 3px;
    }

    nav {
        display: flex;
        gap: 30px;
    }

    nav a {
        color: #333;
        text-decoration: none;
    }

    .hero {
        padding: 110px 10%;
        background: #e9e4dc;
    }

    .subtitle, .section-heading p {
        letter-spacing: 3px;
        font-size: 12px;
    }

    h1 {
        font-family: Georgia, serif;
        font-size: clamp(50px, 7vw, 90px);
        font-weight: normal;
        margin: 20px 0;
    }

    .hero > p:not(.subtitle) {
        max-width: 460px;
        line-height: 1.8;
    }

    .cta {
        display: inline-block;
        margin-top: 25px;
        padding: 16px 25px;
        background: #292521;
        color: white;
        text-decoration: none;
    }

    #configurator {
        padding: 80px 5%;
    }

    .section-heading {
        text-align: center;
        margin-bottom: 40px;
    }

    .section-heading h2, .about h2 {
        font-family: Georgia, serif;
        font-size: 42px;
        font-weight: normal;
    }

    .section-heading span {
        color: #777;
    }

    .about {
        padding: 80px 10%;
        text-align: center;
        background: #e9e4dc;
    }

    footer {
        padding: 30px;
        text-align: center;
        font-size: 12px;
        letter-spacing: 2px;
    }
</style>
