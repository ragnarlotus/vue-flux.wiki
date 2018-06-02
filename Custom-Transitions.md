## Structure

Must receive the slider.

Must have a totalDuration attribute to know how long the transition lasts.

You can initialize data and values on component created() method.

On mounted() method will run the transition.

You can also set the destroyed() method to be run when transition ends.

## Example 1 - Bars 2D

``` html
<flux-grid :slider="slider" :num-rows="numRows" :num-cols="numCols" :index="index" ref="grid"></flux-grid>
```

``` javascript
import FluxGrid from 'vue-flux';

export default {
   components: {
      FluxGrid
   },

   data: () => ({
      index: {},
      numRows: 1,
      numCols: 0,
      tileDuration: 600,
      totalDuration: 0,
      easing: 'ease-in',
      tileDelay: 80,
   }),

   props: {
      slider: Object,
      direction: String
   },

   computed: {
      grid: function() {
         return this.$refs.grid;
      }
   },

   created() {
      this.index = {
         front: this.slider.currentImage.index
      };
      this.numCols = Math.floor(this.slider.size.width / 70);
      this.totalDuration = this.tileDelay * this.numCols + this.tileDuration;
   },

   mounted() {
      this.slider.currentImage.hide();

      this.grid.setCss({
         overflow: 'hidden'
      });

      this.grid.transform((tile, i) => {
         tile.transform({
            transition: 'all '+ this.tileDuration +'ms '+ this.easing +' '+ this.getDelay(i) +'ms',
            opacity: '0.1',
            transform: 'translateY('+ this.slider.size.height +'px)'
         });
      });
   },

   methods: {
      getDelay(i) {
         let delay = i;

         if (this.direction === 'left')
            delay = this.numCols - i - 1;

         return delay * this.tileDelay;
      }
   }
};
```

## Example 2 - Bars 3D

``` html
<flux-grid :slider="slider" :num-rows="numRows" :num-cols="numCols" :index="index" ref="grid"></flux-grid>
```

``` javascript
import FluxGrid from 'vue-flux';

export default {
   components: {
      FluxGrid
   },

   data: () => ({
      index: {},
      numRows: 1,
      numCols: 0,
      tileDuration: 800,
      totalDuration: 0,
      easing: 'ease-out',
      tileDelay: 150,
   }),

   props: {
      slider: Object,
      direction: String
   },

   computed: {
      grid: function() {
         return this.$refs.grid;
      }
   },

   created() {
      this.index = {
         front: this.slider.currentImage.index,
         top: this.slider.nextImage.index,
         bottom: this.slider.nextImage.index,
         left: '#333',
         right: '#333'
      };

      this.numCols = Math.floor(this.slider.size.width / 90);
      this.totalDuration = this.tileDelay * this.numCols + this.tileDuration;
   },

   mounted() {
      this.slider.currentImage.hide();
      this.slider.nextImage.hide();

      this.grid.setCss({
         perspective: '1200px'
      });

      this.grid.transform((tile, i) => {
         tile.setCss({
            transition: 'all '+ this.tileDuration +'ms '+ this.easing +' '+ this.getDelay(i) +'ms'
         });

         tile.turn(this.direction === 'right'? 'bottom' : 'top');
      });
   },

   destroyed() {
      this.slider.currentImage.show();
   },

   methods: {
      getDelay(i) {
         let delay = i;

         if (this.direction === 'left')
            delay = this.numCols - i - 1;

         return delay * this.tileDelay;
      }
   }
};
```