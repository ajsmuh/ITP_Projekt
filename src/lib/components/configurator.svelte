
<script>
    import { Canvas } from 'threlte';
    import { T } from '@threlte/core';
    import { OrbitControls } from '@threlte/extras';

    import PianoModel from './PianoModels.svelte';

    let bodyColor = $state('#171717');
    let lidOpen = $state(true);
    let material = $state('Glossy');

    let loaded = $state(false);
    let loadError = $state('');

    const colors = [
        { name: 'Black', value: '#171717' },
        { name: 'White', value: '#eeeeee' },
        { name: 'Red', value: '#701c25' },
        { name: 'Brown', value: '#59351e' }
    ];
</script>

<div class="configurator">

    <div class="viewer">

        {#if !loaded}
            <div class="loading">
                {#if loadError}
                    <p class="error">The piano model could not be loaded.</p>
                    <p class="error-detail">{loadError}</p>
                {:else}
                    <div class="spinner"></div>
                    <p>Loading your piano...</p>
                {/if}
            </div>
        {/if}

        <Canvas>
            <T.PerspectiveCamera
                makeDefault
                position={[5, 4, 7]}
                fov={45}
            >
                <OrbitControls
                    enableDamping
                    enableZoom
                    enableRotate
                    minDistance={3}
                    maxDistance={12}
                    target={[0, 1, 0]}
                />
            </T.PerspectiveCamera>

            <T.AmbientLight intensity={1.2} />

            <T.DirectionalLight
                position={[5, 8, 5]}
                intensity={2}
            />

            <T.DirectionalLight
                position={[-5, 3, -5]}
                intensity={0.8}
            />

            <PianoModel
                {bodyColor}
                {lidOpen}
                finish={material}
                onLoaded={() => {
                    loaded = true;
                    loadError = '';
                }}
                onError={(error) => {
                    loadError = error.message;
                    loaded = false;
                }}
            />

        </Canvas>
    </div>

    <div class="settings">

        <h2>Customize your piano</h2>

        <section>
            <h3>Body color</h3>

            <div class="colors">
                {#each colors as color}
                    <button
                        class:active={bodyColor === color.value}
                        style:background={color.value}
                        aria-label={color.name}
                        title={color.name}
                        onclick={() => bodyColor = color.value}
                    ></button>
                {/each}
            </div>
        </section>

        <section>
            <h3>Material finish</h3>

            <select bind:value={material}>
                <option>Glossy</option>
                <option>Matte</option>
                <option>Satin</option>
            </select>
        </section>

        <section>
            <h3>Piano lid</h3>

            <button
                class="toggle"
                onclick={() => lidOpen = !lidOpen}
            >
                {lidOpen ? 'Close lid' : 'Open lid'}
            </button>
        </section>

    </div>
</div>

<style>
    .configurator {
        display: grid;
        grid-template-columns: 2fr 1fr;
        gap: 30px;
        padding: 30px;
        background: #f4f1ec;
        min-height: 650px;
    }

    .viewer {
        height: 600px;
        position: relative;
        background: #e8e4dd;
        border-radius: 15px;
        overflow: hidden;
    }

    .settings {
        padding: 25px;
        background: white;
        border-radius: 15px;
    }

    .settings h2 {
        font-size: 25px;
        margin-bottom: 35px;
    }

    section {
        margin-bottom: 30px;
    }

    h3 {
        margin-bottom: 15px;
    }

    .colors {
        display: flex;
        gap: 15px;
    }

    .colors button {
        width: 40px;
        height: 40px;
        border-radius: 50%;
        border: 2px solid #ddd;
        cursor: pointer;
    }

    .colors button.active {
        outline: 2px solid #333;
        outline-offset: 3px;
    }

    select, .toggle {
        padding: 12px;
        width: 100%;
        border: 1px solid #ddd;
        border-radius: 8px;
        background: white;
        cursor: pointer;
    }

    .loading {
        position: absolute;
        inset: 0;
        z-index: 2;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        background: #e8e4dd;
    }

    .error {
        color: #8b2525;
        font-weight: 600;
    }

    .error-detail {
        max-width: 80%;
        color: #777;
        font-size: 12px;
        text-align: center;
    }

    .spinner {
        width: 35px;
        height: 35px;
        border: 4px solid #ccc;
        border-top-color: #333;
        border-radius: 50%;
        animation: spin 1s linear infinite;
    }

    @keyframes spin {
        to { transform: rotate(360deg); }
    }

    @media (max-width: 800px) {
        .configurator {
            grid-template-columns: 1fr;
        }
    }
</style>