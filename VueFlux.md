## Description

This is the main component of the slider and will be the view that display the images.

## Component

The slider preloads all images to make transitions smooth, so depending on size and quantity of images can take a while to begin.

The component can have the following attributes.

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| Options | Object | false | An object containing the slider options |
| Transitions | Object | true | An object defined with the wanted transitions |
| Path | String | false | Base path of the images |
| Images | Array | false | An array with the images URL |

Example:
``` html
<vue-flux
   :options="fluxOptions"
   :images="fluxImages"
   :transitions="fluxTransitions"
   ref="slider">
</vue-flux>

<button @click="$refs.slider.showImage('next')">NEXT</button>
```

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| autoplay | Boolean | false | Autoplay images when loaded |
| fullscreen | Boolean | false | Distributes the slider to take all screen (coming in next release) |
| delay | Integer | 5000 | The time in ms that an image will be displayed before changing to next |
| showPagination | Boolean | false | Shows a list of links representing each image (coming in next release) |
| paginationContent | String | index | The item that will display the link to the image (coming in next release) |
| showControls | Boolean | false | On mouse over display a control panel (coming in next release) |
| showCaption | Boolean | false | Shows a caption in each defined image (coming in next release) |
| width | String | 100% | Defines the slider width |
| height | String | auto | Defines the slider height, if auto then will resize to have 16:9 ratio |

## Transitions

This is an object that will own the transitions to be used between images. The object is build using the transition name and its component.

The transitions will be run in the order defined and then will begin again from the first.

Slider will ignore any interaction while transition is running.

The slider transitions are the following:
- transitionFade
- transitionSwipe
- transitionConcentric
- transitionBars2d
- transitionBars3d
- transitionBlinds2d
- transitionBlinds3d
- transitionBlocks2d1
- transitionBlocks2d2
- transitionBlocks3d
- transitionSlide2d
- transitionSlide3d
- transitionTurn3d
- transitionCamera
- transitionWarp
- transitionZip

Example:
``` javascript
import { VueFlux, Transitions } from 'vue-flux';

let fluxTransitions: {
   transitionFade: Transitions.transitionFade,
   transitionTurn3d: Transitions.transitionTurn3d,
   transitionBlocks2d2: Transitions.transitionBlocks2d2
}
```

## Path

Is the base path of the images. For example if all the images are located in /img/slide/example you can set it and then in the images array just use the file names.

## Images

The array containing the image URLs to be displayed.

## Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| play | index | Will start displaying the images by the interval specified in config. The index is the image number to start with, and can also be 'previous' and 'next'|
| stop | | Stops playing images and remains in the current |
| showImage | index, transition | Displays the image specified by index and using the specified transition. If no index specified will display next and if no transition specified will use the next defined in transitions |
