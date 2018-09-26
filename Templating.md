**Components which references the slider must be declared as aync (using import) in order to ensure that the ref to slider is rendered already**

## Spinner
To use custom spinner you can do it using spinner slot like this:

``` html
<vue-flux :options="fluxOptions" :images="fluxImages" :transitions="fluxTransitions" ref="slider">
   <custom-spinner slot="spinner"></custom-spinner>
</vue-flux>
```

## Caption
To use custom caption you can do it using caption slot like this:

``` javascript
export default {
   ...
   components: {
      CustomCaption: () => import('CustomCaption.vue')
   }
   ...
}
```

``` html
<vue-flux :options="fluxOptions" :images="fluxImages" :transitions="fluxTransitions" ref="slider">
   <custom-caption slot="caption" :slider="$refs.slider"></custom-caption>
</vue-flux>
```

## Pagination
To use custom pagination you can do it using pagination slot like this:

``` javascript
export default {
   ...
   components: {
      CustomPagination: () => import('CustomPagination.vue')
   }
   ...
}
```

``` html
<vue-flux :options="fluxOptions" :images="fluxImages" :transitions="fluxTransitions" ref="slider">
   <custom-pagination slot="pagination" :slider="$refs.slider"></custom-pagination>
</vue-flux>
```

## Controls
To use custom controls you can do it like this:

``` javascript
export default {
   ...
   components: {
      CustomControls: () => import('CustomControls.vue')
   }
   ...
}
```

``` html
<vue-flux :options="fluxOptions" :images="fluxImages" :transitions="fluxTransitions" ref="slider">
   <custom-controls slot="controls" :slider="$refs.slider"></custom-controls>
</vue-flux>
```

## Index
To use custom index you can do it like this:

``` javascript
export default {
   ...
   components: {
      CustomIndex: () => import('CustomIndex.vue')
   }
   ...
}
```

``` html
<vue-flux :options="fluxOptions" :images="fluxImages" :transitions="fluxTransitions" ref="slider">
   <custom-index slot="index" :slider="$refs.slider"></custom-index>
</vue-flux>
```
