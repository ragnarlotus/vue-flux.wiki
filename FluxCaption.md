## Description

It is a default component to diplay controls with buttons to display previous, next, play and pause.

The slot can be overwritten with custom controls.

## Component

It will display the caption when no transition is active and is defined.

The component can have the following attributes.

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| slider | Object | true | The VueFlux component |

Example:
``` html
<vue-flux :options="fluxOptions" :images="fluxImages" :transitions="fluxTransitions" ref="slider">
    <flux-caption slot="caption" :slider="$refs.slider"></flux-caption>
</vue-flux>
```
