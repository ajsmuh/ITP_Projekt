<script>
    import { GLTF } from '@threlte/extras';

    let {
        bodyColor,
        lidOpen,
        finish,
        onLoaded,
        onError
    } = $props();

    let pianoScene = $state();

    const roughnessValues = {
        Glossy: 0.12,
        Matte: 0.85,
        Satin: 0.4
    };

    $effect(() => {
        if (!pianoScene) return;

        pianoScene.traverse((object) => {
            if (!object.isMesh || !object.material) return;

            const materials = Array.isArray(object.material)
                ? object.material
                : [object.material];

            materials.forEach((mat) => {
                if (!mat) return;

                // The exported Blender model uses material names rather than
                // descriptive object names for its piano body.
                if (mat.name?.startsWith('Black Piano')) {
                    mat.color?.set(bodyColor);
                }

                if (mat.name?.startsWith('Black Piano') || mat.name === 'Material.004') {
                    mat.roughness = roughnessValues[finish] ?? 0.4;
                    mat.needsUpdate = true;
                }
            });

            // Keep compatibility with models that contain a named lid mesh.
            if (object.name?.toLowerCase().includes('lid')) {
                object.rotation.z = lidOpen ? -0.5 : 0;
            }
        });
    });
</script>

<GLTF
    url="/models/piano2.glb"
    bind:scene={pianoScene}
    onload={onLoaded}
    onerror={onError}
/>