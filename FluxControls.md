## Description

It is a default component to diplay controls with buttons to display previous, next, play and pause.

## Component

The component can have the following attributes.

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| slider | Object | true | The VueFlux component |

Example:
``` html
<vue-flux :options="fluxOptions" :images="fluxImages" :transitions="fluxTransitions" ref="slider">
    <flux-controls slot="controls" :slider="$refs.slider"></flux-controls>
</vue-flux>
```
