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
import CustomCaption from 'CustomCaption.vue';

export default {
   components: {
      CustomCaption
   },

   data: () => ({
      mounted: false
   }),

   mounted() {
      this.mounted = true;
   }
}
```

``` html
<vue-flux :options="fluxOptions" :images="fluxImages" :transitions="fluxTransitions" ref="slider">
   <custom-caption v-if="mounted" slot="caption" :slider="$refs.slider"></custom-caption>
</vue-flux>
```

## Pagination
To use custom pagination you can do it using pagination slot like this:

``` javascript
import CustomPagination from 'CustomPagination.vue';

export default {
   components: {
      CustomPagination
   },

   data: () => ({
      mounted: false
   }),

   mounted() {
      this.mounted = true;
   }
}
```

``` html
<vue-flux :options="fluxOptions" :images="fluxImages" :transitions="fluxTransitions" ref="slider">
   <custom-pagination v-if="mounted" slot="pagination" :slider="$refs.slider"></custom-pagination>
</vue-flux>
```

## Controls
To use custom controls you can do it like this:

``` javascript
import CustomControls from 'CustomControls.vue';

export default {
   components: {
      CustomControls
   },

   data: () => ({
      mounted: false
   }),

   mounted() {
      this.mounted = true;
   }
}
```

``` html
<vue-flux :options="fluxOptions" :images="fluxImages" :transitions="fluxTransitions" ref="slider">
   <custom-controls v-if="mounted" slot="controls" :slider="$refs.slider"></custom-controls>
</vue-flux>
```

## Index
To use custom index you can do it like this:

``` javascript
import CustomIndex from 'CustomIndex.vue';

export default {
   components: {
      CustomIndex
   },

   data: () => ({
      mounted: false
   }),

   mounted() {
      this.mounted = true;
   }
}
```

``` html
<vue-flux :options="fluxOptions" :images="fluxImages" :transitions="fluxTransitions" ref="slider">
   <custom-index v-if="mounted" slot="index" :slider="$refs.slider"></custom-index>
</vue-flux>
```
