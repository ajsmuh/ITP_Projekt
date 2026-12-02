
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
    let pianoMaterials = $state();
    let pianoNodes = $state();

    const finishSettings = {
        Glossy: { roughness: 0.08, metalness: 0.18 },
        Matte: { roughness: 0.92, metalness: 0 },
        Satin: { roughness: 0.38, metalness: 0.06 }
    };

    $effect(() => {
        if (!pianoMaterials) return;

        const settings =
            finishSettings[finish] ?? finishSettings.Satin;

        const bodyMaterialNames = [
        'Black Piano',
        'Black Piano.001'
    ];

        bodyMaterialNames.forEach((name) => {
            const mat = pianoMaterials[name];

            if (mat) {
                mat.color.set(bodyColor);
                mat.roughness = settings.roughness;
                mat.metalness = settings.metalness;
                mat.needsUpdate = true;
            }
        });
    });

  $effect(() => {
    if (!pianoScene) return;

    const objects = [];

    pianoScene.traverse((object) => {
        if (!object.isMesh) return;

        object.geometry.computeBoundingBox();

        const box = object.geometry.boundingBox;

        objects.push({
            name: object.name,
            x: Number(object.position.x.toFixed(3)),
            y: Number(object.position.y.toFixed(3)),
            z: Number(object.position.z.toFixed(3)),
            width: Number((box.max.x - box.min.x).toFixed(3)),
            height: Number((box.max.y - box.min.y).toFixed(3)),
            depth: Number((box.max.z - box.min.z).toFixed(3))
        });
    });

    console.table(objects);
});
</script>

<GLTF
    url="/models/piano2.glb"
    bind:scene={pianoScene}
    bind:materials={pianoMaterials}
    bind:nodes={pianoNodes}
    onload={onLoaded}
    onerror={onError}
/>
