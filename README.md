# Solarium

A Liquid Glass surface for Qt 6 / QML. It refracts the content behind it, adds a
frosted blur, lit rims and a rubber-band press, with no images and no web view.

This module is made for **yourMusic** and started as the glass renderer in
[yourLyrics](https://yourlyrics.necois.fun).

## Requirements

- Qt 6.8 or newer with `Quick`, `QuickEffects` and `ShaderTools`
- CMake 3.21 or newer
- A GPU that runs Qt Quick shaders (Metal, D3D11, OpenGL 3 or OpenGL ES 3)

## Use the module

Copy `solarium/` into your project, or add this repository as a submodule.
Then in your `CMakeLists.txt`:

```cmake
add_subdirectory(solarium)

qt_add_executable(myApp src/main.cpp)
qt_add_qml_module(myApp URI MyApp QML_FILES qml/Main.qml)

target_link_libraries(myApp PRIVATE Qt6::Quick Solarium)

if(TARGET Solariumplugin)
    target_link_libraries(myApp PRIVATE Solariumplugin)
endif()
```

Then in QML:

```qml
import QtQuick
import Solarium

Item {
    id: root

    // The item the glass shows through. It must be behind the glass.
    Rectangle {
        id: backdrop
        anchors.fill: parent
        gradient: Gradient {
            GradientStop { position: 0; color: "#3E6B9E" }
            GradientStop { position: 1; color: "#F2D3AE" }
        }
    }

    LiquidGlassView {
        anchors.fill: parent
        backdropSource: backdrop
        material: "regular"   // "regular" | "clear" | "thumb"
        dark: false
        cornerRadius: 22
        capturePad: 40
    }
}
```

Put your labels and buttons in items above `LiquidGlassView`. The glass only
draws the surface.

## Components

### `LiquidGlassView`

The glass surface. Give it the same size as the area you want to cover.

| Property | Type | Default | Use |
| --- | --- | --- | --- |
| `backdropSource` | Item | `null` | Item behind the glass. Required. |
| `material` | string | `"regular"` | `regular`, `clear` or `thumb` (magnified lens). |
| `dark` | bool | `true` | Pick the dark or light optical preset. |
| `glassAppearance` | real | `0.5` | 0 = softer, 1 = more frosted and bright. |
| `cornerRadius` | real | `height / 2` | Corner radius in pixels. |
| `tintColor` | var | `null` | Optional `[r, g, b, a]` tint, each 0..1. |
| `backdropColor` | color | `transparent` | Colour behind the capture, when the source has none. |
| `capturePad` | real | `24` | Extra capture area around the shape. |
| `liveCapture` | bool | `true` | Capture every frame. Turn off for static backdrops. |
| `uiScale` | real | `1.0` | Interface scale. Sets the capture resolution. |

### Stretch on press and drag

The glass has a press-spring and a rubber-band stretch. A `MouseArea` starts
it, and the host item follows `hostScaleX`, `hostScaleY`, `hostTx` and `hostTy`:

```qml
Item {
    id: card
    width: 320
    height: 64

    transform: [
        Scale {
            origin.x: card.width * 0.5
            origin.y: card.height * 0.5
            xScale: glass.hostScaleX
            yScale: glass.hostScaleY
        },
        Translate { x: glass.hostTx; y: glass.hostTy }
    ]

    LiquidGlassView {
        id: glass
        anchors.fill: parent
        backdropSource: backdrop
        cornerRadius: 32
    }

    MouseArea {
        anchors.fill: parent
        onPressed: function (ev) {
            const g = mapToItem(card, ev.x, ev.y)
            const l = mapToItem(glass, ev.x, ev.y)
            glass.beginPress(g.x, g.y, l.x, l.y)
        }
        onPositionChanged: function (ev) {
            if (!pressed) return
            const g = mapToItem(card, ev.x, ev.y)
            const l = mapToItem(glass, ev.x, ev.y)
            glass.updatePress(g.x, g.y, l.x, l.y)
        }
        onReleased: glass.endPress()
        onCanceled: glass.endPress()
    }
}
```

The glass stretches along the drag and squashes across it. `endPress()`
springs it back. `beginPress`, `updatePress`, `endPress` and `resetPress` are
on by default, with no setting to turn on.

### `GlassPillSurface`

A capsule with soft elevation shadows, glass and a frosted fallback.

| Property | Type | Default |
| --- | --- | --- |
| `backdropSource` | Item | `null` |
| `liquidGlass` | bool | `true` |
| `dark` | bool | `true` |
| `capturePad` | real | `24` |

Child items go above the glass. `glass` and `surfaceItem` are exposed.

### `LiquidGlassSlider`

A slider whose thumb grows and swallows the track while you drag it.

| Property | Type | Default |
| --- | --- | --- |
| `value` | real | `0.85` (0..1) |
| `backdropSource` | Item | `null` |
| `liquidGlass` | bool | `true` |
| `dark` | bool | `true` |
| `trackHeight` | real | `5` |

Signal: `moved(real fraction)`.

### `LiquidGlassSwitch`

A switch with the same spring and morph behaviour.

| Property | Type | Default |
| --- | --- | --- |
| `checked` | bool | `false` |
| `backdropSource` | Item | `null` |
| `liquidGlass` | bool | `true` |
| `dark` | bool | `true` |

Signal: `toggled(bool value)`.

### `SoftShadow`

A rounded-rectangle drop shadow drawn on the GPU. Use it for windows, cards and
pills that sit on the glass.

| Property | Type | Default |
| --- | --- | --- |
| `offsetX`, `offsetY` | real | `0` |
| `radius` | real | `0` |
| `blur` | real | `10` |
| `spread` | real | `0` |
| `color` | color | `"#40000000"` |

## Notes

- Set `backdropSource` to a real item. Do not point it at a parent of the glass,
  or the capture includes the glass itself.
- The glass is a `ShaderEffect`. Many large glass panels cost GPU time. Keep
  `liveCapture` off when the backdrop does not move.
- Use a colourful backdrop, such as a blurred image or gradient. Glass over flat
  white shows little refraction.

## License

MIT. See [LICENSE](LICENSE).
