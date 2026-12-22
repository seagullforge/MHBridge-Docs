# Lip sync

[Guide contents](../README.md#start-here) · [Animation](03-animation.md) · [Troubleshooting](08-troubleshooting.md)

Lip sync moves the mouth of your character to match speech. MHBridge doesn't analyze audio: Unreal or
a lip sync tool does, and MHBridge turns the result into controls of the MetaHuman rig.

This page assumes a character that is already imported and standing in a scene, as described in
[Import a MetaHuman into Unity](01-quick-start.md).

![A diagram of the two routes. Recorded lines go through MetaHuman Animator into a facial clip. Live audio goes through a lip sync tool, the LipSyncProxy, and MH Lip Sync Driver into MHFace.](images/13-lip-sync/00-connection-diagram.png)

Pick the route by your audio:

| Your audio | Route |
|---|---|
| Recorded lines, and you want the best quality | [Solve the speech in Unreal](#solve-recorded-speech-in-unreal). You need neither the driver nor the proxy. |
| Microphone, voice chat, or many lines that you don't want to solve one by one | [Connect a lip sync tool](#connect-a-lip-sync-tool). |
| Text-to-speech, or a stream that sends visemes or ARKit weights | [Set the weights from code](09-api-reference.md#lip-sync-from-code). You need the driver, but not the proxy. |

Every route works with any language, because visemes describe mouth shapes rather than words. How well
a language is recognized depends on the tool that analyzes the audio.

## On this page

- [Solve recorded speech in Unreal](#solve-recorded-speech-in-unreal)
- [Connect a lip sync tool](#connect-a-lip-sync-tool)
- [Tune the mouth poses](#tune-the-mouth-poses)
- [Combine lip sync with facial animation](#combine-lip-sync-with-facial-animation)
- [Example: uLipSync](#example-ulipsync)
- [Troubleshooting](#troubleshooting)
- [For programmers](#for-programmers)

## Solve recorded speech in Unreal

This route gives the best result. MetaHuman Animator in Unreal Engine 5.8 or later generates facial
animation from an audio file, and you play it in Unity as an ordinary clip.

1. In the Unreal Content Browser, import the recording as a **SoundWave** asset.
2. Right-click in the Content Browser and select **MetaHuman Animator > MetaHuman Performance**.
3. In the new asset, set **Input Type** to **Audio**, and then assign the **SoundWave** asset.
4. Click **Process**, and then click **Export Animation**.
5. Export the Anim Sequence and import it into Unity as described in [Facial takes](03-animation.md#facial-takes).

To add speech to a character that already plays a facial clip, set **Process Mask** to **Mouth Only**
before you click **Process**. Then put the speech on a layer above the facial clip, in an Animator
Controller or in Timeline. The brows and the eyes come from the lower layer, and the mouth comes from
the speech, so a smile in the lower layer doesn't show.

Unreal writes the unused brow and eye controls into the file as flat zero curves. On import, MHBridge
removes them from a take in which only the mouth moves, and logs the result:

```text
[MHBridge] 'Assets/Anims/Speech.fbx': 'Speech' animates only the mouth, so 57 empty curves were removed. It layers over another facial clip.
```

MHBridge recognizes such a take by its curves: the mouth moves, and the brows and the eyes stay at
zero for the whole take. A full-face take with a still upper face, such as one keyed by hand, loses
the same curves. In an Animator state with **Write Defaults** on, the result is the same, because
the brows and the eyes return to neutral. With **Write Defaults** off, they keep their values from
the previous state. To return them to neutral, turn on **Write Defaults** for the state of that take.

If you imported such a take with an earlier MHBridge version (before 1.3.0), right-click the FBX file and select
**Reimport**.

## Connect a lip sync tool

Most lip sync tools write blend shape weights to a `SkinnedMeshRenderer`. A tool can't write to the
head of a MetaHuman, because the rig owns its blend shapes and bones move most of the mouth. Instead,
the tool writes to a *proxy*: a renderer with an empty mesh that carries the blend shape names that
tools expect. The **MH Lip Sync Driver** component reads those weights and moves the face.

1. Place your character in a scene and select its root GameObject.
2. In the Inspector, on the **MHFace** component, click **Add Lip Sync**. The character gets an
   **MH Lip Sync Driver** component and a child GameObject named `LipSyncProxy`.

   ![The MHFace inspector with the Add Lip Sync button](images/13-lip-sync/01-unity-add-lip-sync.png)

3. In your lip sync tool, select the `SkinnedMeshRenderer` of the `LipSyncProxy` GameObject as the
   face.
4. Map the sounds of the tool to the blend shapes of the proxy. If the tool offers a preset for Oculus
   visemes or for ARKit, the names already match.
5. Press **Play**.

The `SkinnedMeshRenderer` of the proxy is disabled on purpose, because it has nothing to draw.

For every step in a real tool, see [Example: uLipSync](#example-ulipsync).

> [!NOTE]
> MHBridge is tested with uLipSync 3.1.5. Another tool works the same way if it can write blend
> shape weights to a renderer that you choose.

### Choose visemes or ARKit shapes

The proxy carries two sets of blend shapes. Use the set that your tool writes, and only that one: with
both, the mouth opens twice as far.

| | **Visemes** | **ARKit shapes** |
|---|---|---|
| What one shape means | The whole mouth pose of a sound | One movement of one part of the face |
| Names on the proxy | 15 names with a prefix, such as `viseme_aa` and `viseme_PP` | 52 names, such as `jawOpen` and `mouthPucker` |
| Who writes them | Tools that recognize sounds, and most text-to-speech services | Tools and services that output face capture data |
| Rest of the face | Comes from your facial clip | Brow, eye, and cheek shapes add to your facial clip |
| Where you change the result | [Viseme mapping](#change-the-pose-of-a-viseme) | [ARKit mapping](#change-the-arkit-mapping) |

If your tool supports both, use visemes. Their poses are made for the MetaHuman rig, and you can tune
each sound.

### Decide whether you need the proxy

The proxy is only a place for a tool to write to. It depends on who writes the weights, not on the set
of shapes:

| Source | Driver | Proxy |
|---|---|---|
| A tool that writes blend shapes, visemes or ARKit | Yes | Yes |
| Your own code that calls `SetViseme` or `SetArkit` | Yes | No |
| A recorded Live Link Face CSV | No | No. [Bake it into a clip](03-animation.md#part-b--the-arkit-path). |
| A take solved in Unreal | No | No |

To add the driver without the proxy, select **Add Component > MHBridge > MH Lip Sync Driver**.

## Tune the mouth poses

A *mapping* says which rig controls each viseme or ARKit shape moves, and how far. Both built-in
mappings work without any setup, so change them only when a sound looks wrong on your character.

### Find the wrong viseme

1. Select the character in a scene. On the **MH Lip Sync Driver** component, expand **Test visemes**.
2. Move a slider to see the pose on the face. The sliders work in Edit mode and in Play mode.

   ![The MH Lip Sync Driver inspector with the viseme sliders](images/13-lip-sync/04-unity-lip-sync-driver.png)

Each viseme stands for a group of sounds:

| Viseme | Sounds | Viseme | Sounds |
|---|---|---|---|
| `PP` | p, b, m | `RR` | r |
| `FF` | f, v | `aa` | a, as in "father" |
| `TH` | th | `E` | e, as in "bed" |
| `DD` | t, d | `I` | i, as in "see" |
| `kk` | k, g | `O` | o, as in "go" |
| `CH` | ch, j, sh | `U` | u, as in "too" |
| `SS` | s, z | `sil` | Silence. It has no controls, so the mouth returns to the clip. |
| `nn` | n, l | | |

### Change the pose of a viseme

First, give the driver a mapping that you can edit:

1. On the **MH Lip Sync Driver** component, click **Create Viseme Mapping…** and save the asset. The
   asset starts as a copy of the built-in poses, and the driver uses it at once.
2. Select the asset.

Then change a pose in one of two ways. To pose the mouth by hand, use the
[Face Board](02-face-board.md):

1. Open the Face Board, reset the pose, and move the handles until the mouth has the shape of the
   sound.
2. Click **Save Pose**, and save the JSON file in the `Assets` folder.
3. On the **MHFace** component, turn off **Enable GUI Controls**. While it is on, the Face Board
   overrides the lip sync.
4. In the mapping asset, under **Face Board pose**, select the **Viseme** to replace.
5. Drag the JSON file into **Pose File**, and click **Replace Pose**.

   ![The viseme mapping inspector with the Face Board pose section](images/13-lip-sync/05-viseme-mapping-face-board.png)

**Mouth Only** takes the jaw, the lips, the tongue, and the teeth from the file, and leaves the brows
and the eyes to your facial clip. Turn it off if the viseme has to move the whole face.

To adjust a pose by numbers instead, expand it under **Poses**:

- **Control** is the name of a rig control, such as `CTRL_expressions.jawOpen`.
- **Scale** is the value of that control at the full strength of the viseme, from 0 to 1. To open the
  mouth less on `aa`, lower the scale of `jawOpen`.

To check the control names, click **Validate**. To return to the built-in poses, click
**Reset to Built-in**.

Keep the following in mind:

- A mapping asset replaces all the built-in poses. A viseme that you delete from it no longer moves
  the mouth.
- For `PP`, keep the `mouthLipsTogether` controls at 1. They close the lips.

### Change the ARKit mapping

ARKit shapes use their own mapping asset, the same one that bakes Live Link Face takes. To create and
edit it, see [The mapping table](03-animation.md#the-mapping-table). Then assign the asset to
**Arkit Mapping** on the **MH Lip Sync Driver** component. The driver doesn't pick it up on its own.

## Combine lip sync with facial animation

The driver blends the speech over the facial clip that already plays:

- The brows, the eyes, and the rest of the upper face always come from the clip.
- The mouth follows the speech while the character speaks, and returns to the clip in silence.
- A smile or a frown from the clip stays visible during speech, at a reduced strength.

| Field | Default | What it does |
|---|---|---|
| **Weight** | `1` | The strength of the lip sync. At `0`, only the clip shows. |
| **Smoothing** | `0.05` | The time in seconds that a weight set from code takes to settle. It doesn't affect the proxy, because lip sync tools smooth their own output. |
| **Mouth Corner Fade** | `0.3` | How much a smile or a frown from the clip fades while the character speaks. |
| **Proxy** | the created proxy | The renderer that the lip sync tool writes to. |
| **Viseme Mapping** | empty | Your own mouth poses. Empty means the built-in ones. |
| **Arkit Mapping** | empty | Your own ARKit table. Empty means the built-in one, even when the project has an `MHArkitMapping` asset. |

## Example: uLipSync

[uLipSync](https://github.com/hecomi/uLipSync) is a free tool that analyzes speech while it plays. It
recognizes sounds, so this example uses visemes.

### Set up uLipSync

1. Install uLipSync as its README describes, and add lip sync to your character as in
   [Connect a lip sync tool](#connect-a-lip-sync-tool).
2. Create a GameObject with an **Audio Source** component, and assign your voice clip.
3. Add the **uLipSync** component to the same GameObject, and select a **Profile**.
4. Add the **uLipSyncBlendShape** component to the same GameObject.
5. Under **Skinned Mesh Renderer**, turn off **Find From Children**, and then drag the
   `LipSyncProxy` GameObject into the field.
6. Under **LipSync Update Method**, select **Update**. With the default **LateUpdate**, the mouth is
   one frame late.
7. Under **Blend Shapes**, add an entry for each phoneme of the profile. uLipSync doesn't match the
   names on its own, so fill in the table by hand:

   | Phoneme | Blend shape |
   |---|---|
   | `A` | `viseme_aa` |
   | `I` | `viseme_I` |
   | `U` | `viseme_U` |
   | `E` | `viseme_E` |
   | `O` | `viseme_O` |
   | `S` | `viseme_SS` |
   | `-` | `viseme_sil` |

   ![The uLipSyncBlendShape inspector with the LipSyncProxy renderer and the phoneme table](images/13-lip-sync/02-ulipsync-blend-shape.png)

8. On the **uLipSync** component, add an entry to the **On Lip Sync Update** event, and select the
   `uLipSyncBlendShape.OnLipSyncUpdate` method from the dynamic group.

   ![The uLipSync inspector with the On Lip Sync Update event and the profile](images/13-lip-sync/03-ulipsync-event-profile.png)

9. Press **Play**.

The sample profiles know only the sounds in this table. To close the lips on p, b, and m, or to match
your own voice, [calibrate a profile](#calibrate-a-profile).

### Skip the table with a script

If you don't mind one small script, you need neither the **uLipSyncBlendShape** component nor the
proxy. The driver already knows the phoneme names of the sample profiles:

```csharp
using MHBridge;
using uLipSync;
using UnityEngine;

public sealed class SpeechToMetaHuman : MonoBehaviour
{
    [SerializeField] private MHLipSyncDriver driver;

    // Select this method in the On Lip Sync Update event of the uLipSync component.
    public void OnLipSyncUpdate(LipSyncInfo info)
    {
        // uLipSync sends every phoneme of the profile once a frame. A phoneme that it leaves out
        // goes back to zero.
        driver.ResetInputs();
        if (info.phonemeRatios == null) return;
        foreach (var pair in info.phonemeRatios)
            driver.SetViseme(pair.Key, pair.Value * info.volume);
    }
}
```

1. Set up the **Audio Source** and the **uLipSync** component as in steps 2 and 3 of
   [Set up uLipSync](#set-up-ulipsync).
2. Add the script to the same GameObject, and assign the **MH Lip Sync Driver** of your character.
3. In the **On Lip Sync Update** event, select the `SpeechToMetaHuman.OnLipSyncUpdate` method from the
   dynamic group.

Use either the script or the **uLipSyncBlendShape** component. With both, the mouth opens too far.

### Calibrate a profile

The sample profiles were recorded with one voice and know only the sounds in the table. For the best
result, make a profile for each voice as described in
[Calibration](https://github.com/hecomi/uLipSync#calibration) in the uLipSync README.

While you calibrate, add a `PP` phoneme for closed lips, and map it to `viseme_PP` on the
**uLipSyncBlendShape** component. The script in [Skip the table with a script](#skip-the-table-with-a-script)
knows `PP` without a table. Short closures can still be missed. For lines where they matter,
[solve the speech in Unreal](#solve-recorded-speech-in-unreal).

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| The mouth doesn't move with a lip sync tool | The tool writes to the head mesh. Point it at the `LipSyncProxy` renderer. Or **Enable GUI Controls** is on for `MHFace`, so the Face Board overrides the lip sync. In that case, the Console shows a warning when you enter Play mode. |
| The lips don't close on p, b, and m | The tool never reports that sound. With uLipSync, add the `PP` phoneme as described in [Calibrate a profile](#calibrate-a-profile). |
| The mouth opens too far | Two sources drive it at once: visemes and ARKit shapes, or a tool and your own script. Keep one. |
| **Replace Pose** changes a pose, but the face looks the same | The driver uses another mapping. Assign your asset to **Viseme Mapping** on the **MH Lip Sync Driver** component. |
| The face ignores the sliders under **Test visemes** | **Enable GUI Controls** is on for `MHFace`. Turn it off. |

For facial clips that don't play, see [Animation troubleshooting](03-animation.md#troubleshooting).

## For programmers

See [Lip sync from code](09-api-reference.md#lip-sync-from-code) for the members of `MHLipSyncDriver`
and an example that plays the visemes of a text-to-speech service.
