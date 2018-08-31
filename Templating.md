## Spinner
To use custom spinner you can do it using spinner slot like this:

``` html
<vue-flux :options="fluxOptions" :images="fluxImages" :transitions="fluxTransitions" ref="slider">
   <component slot="spinner" :slider="$refs.slider"></component>
</vue-flux>
```

## Caption
To use custom caption you can do it using caption slot like this:

``` html
<vue-flux :options="fluxOptions" :images="fluxImages" :transitions="fluxTransitions" ref="slider">
   <component slot="caption" :slider="$refs.slider"></component>
</vue-flux>
```

## Pagination
To use custom pagination you can do it using pagination slot like this:

``` html
<vue-flux :options="fluxOptions" :images="fluxImages" :transitions="fluxTransitions" ref="slider">
   <component slot="pagination" :slider="$refs.slider"></component>
</vue-flux>
```

## Controls
To use custom controls you can do it like this:

``` html
<vue-flux :options="fluxOptions" :images="fluxImages" :transitions="fluxTransitions" ref="slider">
   <component slot="controls" :slider="$refs.slider"></component>
</vue-flux>
```

## Index
To use custom index you can do it like this:

``` html
<vue-flux :options="fluxOptions" :images="fluxImages" :transitions="fluxTransitions" ref="slider">
   <component slot="index" :slider="$refs.slider"></component>
</vue-flux>
```
