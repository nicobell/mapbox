<template>
  <div ref="mapContainer" class="map-container"></div>
  <div class="slider-container">
  </div>
  <div v-if="isCardVisible" class="map-overlay right" ref="propertiesCardRef"></div>
</template>

<script setup lang="ts">
import mapboxgl from "mapbox-gl";
import "mapbox-gl/dist/mapbox-gl.css";
import { computed, nextTick, onMounted, onUnmounted, ref, shallowRef, watch } from "vue";
import type {
  InteractionEvent,
  Map,
  GeoJSONFeature
} from 'mapbox-gl';


const map = shallowRef<Map | null>(null);
const mapContainer = ref<HTMLElement>();
const propertiesCardRef = ref<HTMLElement>();
const selectedFeature = ref<GeoJSONFeature | null>(null);
const slider = ref(0);
const isCardVisible = computed(() => !!selectedFeature.value)

function onChange() {
  map.value?.setZoom(slider.value);
}

const maxZoom = ref<number>(10);
const minZoom = ref<number>(3);
const startZoom = ref<number>(5);

onMounted(() => {
  mapboxgl.accessToken = import.meta.env.VITE_MAPBOX_ACCESS_TOKEN;

  map.value = new mapboxgl.Map({
    container: mapContainer.value as HTMLElement,
    style: "mapbox://styles/nicobell/cmmnx6fyx003y01qz5eeg7ww4", //"mapbox://styles/mapbox/standard",
    //style: 'mapbox://styles/mapbox/standard-satellite',
    /* config: {
      basemap: {
        theme: 'monochrome'
      }
    }, */
    center: [11.4063543, 45.6348591],
    maxZoom: maxZoom.value,
    minZoom: minZoom.value,
    zoom: startZoom.value,
  });

  if (!map.value) return;

  const m = map.value;

  /* m.on('style.load', () => {
   m.setFog({
    color: '#095d58'
   }); // Set the default atmosphere style
  }); */


  /* ------ add a default marker with custom popup ------ */
  const popup = new mapboxgl.Popup({
    offset: 90
  })
    .setText('Construction on the Washington Monument began in 1848.')
    .addClassName('popup');

  const marker = new mapboxgl.Marker({
    color: '#9c3046',
    scale: 1.5,
    anchor: 'bottom'
  })
    .setLngLat([-74.0060, 40.7128])
    .setPopup(popup)
    .addTo(m);


  /* ------ add markers based on features ------ */
  for (const geomarker of geojson.features) {
    // Create a DOM element for each marker.
    const el = document.createElement('div');
    const width = geomarker.properties.iconSize[0];
    const height = geomarker.properties.iconSize[1];
    el.className = 'geomarker';
    el.style.backgroundImage = `url(https://picsum.photos/id/${geomarker.properties.imageId}/${width}/${height})`;
    //el.style.width = `${width}px`;
    //el.style.height = `${height}px`;
    el.style.backgroundSize = '100%';
    //el.tabIndex = 0;
    //el.ariaLabel = `Marker with image of the ${geomarker.properties.label}`;

    el.addEventListener('click', () => {
      //window.alert(geomarker.properties.label);
      m.flyTo({
        center: geomarker.geometry.coordinates as [number, number],
        duration: 1000,
        zoom: 10
      })
    });

    // Add markers to the map.
    new mapboxgl.Marker(el)
      .setLngLat(geomarker.geometry.coordinates as [number, number])
      .addTo(m);
  }

  m.on('load', () => {
    /*m.addSource('mapbox-terrain', {
      type: 'vector',
      // Use any Mapbox-hosted tileset using its tileset id.
      // Learn more about where to find a tileset id:
      // https://docs.mapbox.com/help/glossary/tileset-id/
      url: 'mapbox://mapbox.mapbox-terrain-v2'
    });
   m.addLayer({
      'id': 'terrain-data',
      'type': 'line',
      'source': 'mapbox-terrain',
      'source-layer': 'contour',
      'layout': {
        'line-join': 'round',
        'line-cap': 'round'
      },
      'paint': {
        'line-color': '#ff69b4',
        'line-width': 1
      },
      slot: 'middle' // middle slot in Mapbox Standard style
    }); */

    /* ------ circles style layer */
    /* m.addSource('earthquakes', {
      type: 'geojson',
      // Use a URL for the value for the `data` property.
      data: 'https://docs.mapbox.com/mapbox-gl-js/assets/earthquakes.geojson'
    });
    m.addLayer({
      'id': 'earthquakes-layer',
      'type': 'circle',
      'source': 'earthquakes',
      'paint': {
        'circle-radius': 4,
        'circle-stroke-width': 2,
        'circle-color': 'red',
        'circle-stroke-color': 'white'
      }
    }); */

    /*m.addSource('mapillary', {
      'type': 'vector',
      'tiles': [
        'https://tiles.mapillary.com/maps/vtp/mly1_public/2/{z}/{x}/{y}?access_token=MLY|4142433049200173|72206abe5035850d6743b23a49c41333'
      ],
      'minzoom': 6,
      'maxzoom': 14
    });
   m.addLayer({
      'id': 'mapillary', // Layer ID
      'type': 'line',
      'source': 'mapillary', // ID of the tile source created above
      // Source has several layers. We visualize the one with name 'sequence'.
      'source-layer': 'sequence',
      'layout': {
        'line-cap': 'round',
        'line-join': 'round'
      },
      'paint': {
        'line-opacity': 0.6,
        'line-color': 'rgb(53, 175, 109)',
        'line-width': 2
      },
      slot: 'middle' // middle slot in Mapbox Standard style
    }); */

    /* ------ polygon style layer ------ */
    /*m.addSource('maine', {
      'type': 'geojson',
      'data': {
        'type': 'Feature',
        'geometry': {
          'type': 'Polygon',
          'coordinates': [
            [
              [-67.13734, 45.13745],
              [-66.96466, 44.8097],
              [-68.03252, 44.3252],
              [-69.06, 43.98],
              [-70.11617, 43.68405],
              [-70.64573, 43.09008],
              [-70.75102, 43.08003],
              [-70.79761, 43.21973],
              [-70.98176, 43.36789],
              [-70.94416, 43.46633],
              [-71.08482, 45.30524],
              [-70.66002, 45.46022],
              [-70.30495, 45.91479],
              [-70.00014, 46.69317],
              [-69.23708, 47.44777],
              [-68.90478, 47.18479],
              [-68.2343, 47.35462],
              [-67.79035, 47.06624],
              [-67.79141, 45.70258],
              [-67.13734, 45.13745]
            ]
          ]
        }
      }
    });
   m.addLayer({
      'id': 'maine',
      'type': 'fill',
      'source': 'maine', // reference the data source
      'layout': {},
      'paint': {
        'fill-color': '#0080ff', // blue color fill
        'fill-opacity': 0.5
      }
    });
   m.addLayer({
      'id': 'outline',
      'type': 'line',
      'source': 'maine',
      'layout': {},
      'paint': {
        'line-color': '#000',
        'line-width': 3
      }
    }); */

    /* ------ circle layer with highlight state and selected state ------ */
    /* ------ assegnazione statica di pain property ------ */
    /* m.addSource('airports', {
      'type': 'vector',
      'url': 'mapbox://mapbox.04w69w5j',
      'promoteId': 'abbrev'
    });
    m.addLayer({
      'id': 'airport',
      'source': 'airports',
      'source-layer': 'ne_10m_airports',
      'type': 'circle',
      'paint': {
        'circle-color': [
          'case',
          ['boolean', ['feature-state', 'selected'], false],
          '#ff0000',
          '#095d58'
        ],
        'circle-stroke-width': 2,
        'circle-stroke-color': '#ffffff',
        'circle-opacity': [
          'interpolate',
          ['exponential', 1],
          ['get', 'scalerank'],
          0,
          0.1,
          10,
          1
        ]
      }
    }); */
    /* ------ interpolazione dinamica paint property con zoom e case annidati ------ */
    /* m.setPaintProperty('airport', 'circle-radius', [
      'interpolate',
      ['exponential', 1],
      ['zoom'],
      2,
      ['case',
        ['boolean', ['feature-state', 'selected'], false],
        4,
        ['boolean', ['feature-state', 'highlight'], false],
        4,
        2
      ],
      6,
      [
        'case',
        ['boolean', ['feature-state', 'selected'], false],
        12,
        ['boolean', ['feature-state', 'highlight'], false],
        12,
        10
      ]
    ]) */

    // Clicking on a feature will highlight it and display its properties in the card
    /* m.addInteraction('click', {
      type: 'click',
      target: { layerId: 'airport' },
      handler: (e: InteractionEvent) => {
        // clicked feature
        const feature = e.feature as GeoJSONFeature;

        // deselect previous
        if (selectedFeature.value)
          m.setFeatureState(selectedFeature.value, { selected: false });

        // select new
        selectedFeature.value = feature;
        m.setFeatureState(feature, { selected: true });

        showCard(feature);
      }
    }); */

    // Clicking on the map will deselect the selected feature
    /* m.addInteraction('map-click', {
      type: 'click',
      handler: () => {
        if (selectedFeature.value) {
          // deselect current
          m.setFeatureState(selectedFeature.value, { selected: false });
          selectedFeature.value = null;

          //propertiesCardRef.value.style.display = 'none';
        }
      }
    }); */

    // Hovering over a feature will highlight it
    /* m.addInteraction('mouseenter', {
      type: 'mouseenter',
      target: { layerId: 'airport' },
      handler: (e: InteractionEvent) => {
        const feature = e.feature as GeoJSONFeature;
        // highlight current
        m.setFeatureState(feature, { highlight: true });
        m.getCanvas().style.cursor = 'pointer';
      }
    }); */

    // Moving the mouse away from a feature will remove the highlight
    /* m.addInteraction('mouseleave', {
      type: 'mouseleave',
      target: { layerId: 'airport' },
      handler: (e: InteractionEvent) => {
        const feature = e.feature as GeoJSONFeature;
        // reset current
        m.setFeatureState(feature, { highlight: false });
        m.getCanvas().style.cursor = 'default';
      }
    }); */
  });

  m.on('zoom', () => {
    slider.value = m.getZoom()
  })

  // add zoom buttons widget
  m.addControl(new mapboxgl.NavigationControl());
})

/* function showCard(feature: any) {
  nextTick(() => {
    propertiesCardRef.value!.innerHTML = `
    <div class="map-overlay-inner">
      <code>${feature.properties.name}</code><hr>
      ${Object.entries(feature.properties)
        .map(([key, value]) => `<li><b>${key}</b>: ${value}</li>`)
        .join('')}
    </div>`;
  })

  //propertiesCardRef.value.style.display = 'block';
}; */

onUnmounted(() => {
  map.value!.remove();
  map.value = null;
})

const geojson = {
  'type': 'FeatureCollection',
  'features': [
    {
      'type': 'Feature',
      'properties': {
        'label': 'boat and human',
        'imageId': 1011,
        'iconSize': [60, 60]
      },
      'geometry': {
        'type': 'Point',
        'coordinates': [-66.324462, -16.024695]
      }
    },
    {
      'type': 'Feature',
      'properties': {
        'label': 'lighthouse',
        'imageId': 870,
        'iconSize': [50, 50]
      },
      'geometry': {
        'type': 'Point',
        'coordinates': [-61.21582, -15.971891]
      }
    },
    {
      'type': 'Feature',
      'properties': {
        'label': 'dog',
        'imageId': 837,
        'iconSize': [40, 40]
      },
      'geometry': {
        'type': 'Point',
        'coordinates': [-63.292236, -18.281518]
      }
    }
  ]
};

</script>

<style>

/* make the map container fill its parent */
.map-container {
  width: 100%;
  height: 100%;
}

.map-overlay {
  color: #000;
  padding: 1rem;
  position: fixed;
  left: 0;
  top: 0;
  width: 30rem;
  background-color: rgba(0, 0, 0, .4);
}

.map-overlay-inner {
  padding: 2rem;
  background: #fff;
  overflow: scroll;
  white-space: nowrap;
  scrollbar-width: none;
}

.geomarker {
  display: block;
  border: none;
  border-radius: 50%;
  cursor: pointer;
  padding: 0;
  background-size: cover;
  width: 48px;
  height: 48px;
}

.popup {
  color: #9c3046;
}

.slider-container {
  position: fixed;
  bottom: 10rem;
  left: 1rem;
}
.slider {
  width: 200px;
}

</style>