
<script>
    import { GLTF } from '@threlte/extras';
    import { T } from '@threlte/core';

    let {
        bodyColor,
        lidOpen
    } = $props();

    let pianoScene = $state();

    // Updates the piano when the user changes its settings.
    $effect(() => {
        if (!pianoScene) return;

        pianoScene.traverse((object) => {
            if (!object.isMesh) return;

            // Changes the color of the piano body.
            if (object.name === 'PianoBody') {
                object.material.color.set(bodyColor);
            }

            // Opens or closes the piano lid.
            if (object.name === 'PianoLid') {
                object.rotation.z = lidOpen ? -0.5 : 0;
            }
        });
    });
</script>

<GLTF
    url="/models/piano.glb"
    bind:scene={pianoScene}
/>
