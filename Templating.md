## Pagination

To customize the appearance of the pagination you can do it like this:

``` html
<vue-flux :options="fluxOptions" :images="fluxImages" :transitions="fluxTransitions" :captions="fluxCaptions" ref="slider">
   <template slot-scope="paginationItem" slot="paginationItem">{{ paginationItem.index }}</template>
</vue-flux>
```

This will change only the appearance, the link and title taken from caption is managed by the slider automatically

## Controls

To customize the appearance of the controls you can do it like this:
``` html
<vue-flux :options="fluxOptions" :images="fluxImages" :transitions="fluxTransitions" :captions="fluxCaptions" ref="slider">
   <template slot="controls">
      <span @click="slider.showImage('previous')">PREVIOUS</span>
      <span @click="slider.toggleAutoplay()">TOGGLE</span>
      <span @click="slider.showImage('next')">NEXT</span>
   </template>
</vue-flux>
```
