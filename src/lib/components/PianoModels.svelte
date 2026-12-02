
<script>
    import { GLTF } from '@threlte/extras';

    let {
        bodyColor,
        lidOpen,
        finish,
        onLoaded
    } = $props();

    let pianoScene = $state();

    $effect(() => {
        if (!pianoScene) return;

        pianoScene.traverse((object) => {
            if (!object.isMesh) return;

            if (object.name === 'PianoBody') {
                object.material.color.set(bodyColor);
            }

            if (object.name === 'PianoLid') {
                object.rotation.z = lidOpen ? -0.5 : 0;
            }

            const materials = Array.isArray(object.material)
                ? object.material
                : [object.material];

            const roughnessValues = {
                Glossy: 0.12,
                Matte: 0.85,
                Satin: 0.4
            };

            materials.forEach((mat) => {
                if (mat && 'roughness' in mat) {
                    mat.roughness = roughnessValues[finish];
                    mat.needsUpdate = true;
                }
            });
        });
    });
</script>

<GLTF
    url="/models/piano.glb"
    bind:scene={pianoScene}
    onload={onLoaded}
/>
