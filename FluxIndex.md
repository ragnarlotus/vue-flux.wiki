## Description

It is a default component to diplay an index of all images so it is a good resource when the slider contains many images.

## Component

The component can have the following attributes.

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| slider | Object | true | The VueFlux component |

Example:
``` html
<vue-flux :options="fluxOptions" :images="fluxImages" :transitions="fluxTransitions" ref="slider">
    <flux-index slot="index" :slider="$refs.slider"></flux-index>
</vue-flux>
```
