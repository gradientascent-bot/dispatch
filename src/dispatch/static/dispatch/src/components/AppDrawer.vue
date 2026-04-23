<template>
  <v-navigation-drawer permanent :width="mini ? 220 : 440" class="background1" v-if="showChildPane">
    <v-layout class="h-100 d-flex flex-column">
      <v-navigation-drawer width="220" permanent :rail="mini" class="flex-grow-1">
        <v-list density="compact" nav>
          <v-list-item
            v-for="(route, index) in routes"
            :key="index"
            :to="{ name: route.name }"
            :prepend-icon="route.meta.icon"
            :title="route.meta.title"
          />
          <v-list-item
            @click.stop="toggleMiniNav()"
            :prepend-icon="mini ? 'mdi-chevron-right' : 'mdi-chevron-left'"
            title="Minimize"
          />
        </v-list>
        
        <!-- Version display for mini nav -->
        <div class="version-display" v-if="mini">
          <v-tooltip location="right" :text="`Version: ${formatHash(currentVersion())}`">
            <template #activator="{ props }">
              <div v-bind="props" class="pa-2 text-center">
                <v-icon size="small" color="gray5">mdi-information-outline</v-icon>
              </div>
            </template>
          </v-tooltip>
        </div>
        
        <!-- Version display for expanded nav -->
        <div class="version-display" v-else>
          <v-divider class="mb-2" />
          <div class="px-4 pb-2">
            <v-list-item
              density="compact"
              :href="`https://github.com/Netflix/dispatch/commit/${currentVersion()}`"
              target="_blank"
              class="text-caption"
              v-if="currentVersion() && currentVersion() !== 'Unknown'"
            >
              <template #prepend>
                <v-icon size="small" color="gray5">mdi-information-outline</v-icon>
              </template>
              <v-list-item-title class="text-caption text-gray5">
                Version: {{ formatHash(currentVersion()) }}
              </v-list-item-title>
            </v-list-item>
            <div v-else class="d-flex align-center px-3 py-1">
              <v-icon size="small" color="gray5" class="mr-3">mdi-information-outline</v-icon>
              <span class="text-caption text-gray5">Version: Unknown</span>
            </div>
          </div>
        </div>
      </v-navigation-drawer>
      <v-navigation-drawer width="220" class="flex-grow-1">
        <v-list density="compact" nav>
          <v-list-item>
            <v-text-field
              v-if="showFilter"
              v-model="q"
              append-inner-icon="mdi-magnify"
              label="Filter"
              single-line
              hide-details
            />
          </v-list-item>
          <span v-for="(subRoutes, group, idx) in children" :key="group">
            <v-list-subheader class="text-capitalize">
              {{ group }}
            </v-list-subheader>
            <v-list-item
              v-for="(route, subIndex) in subRoutes"
              :key="subIndex"
              :to="{ name: route.name, query: childrenQueryParams }"
            >
              <v-list-item-title>{{ route.meta.title }}</v-list-item-title>
            </v-list-item>
            <v-divider v-if="idx != Object.keys(children).length - 1" />
          </span>
        </v-list>
      </v-navigation-drawer>
    </v-layout>
  </v-navigation-drawer>
  <v-navigation-drawer permanent width="220" :rail="mini" v-else class="d-flex flex-column">
    <v-list density="compact" nav class="flex-grow-1">
      <v-list-item
        v-for="(route, index) in routes"
        :key="index"
        :to="{ name: route.name }"
        :prepend-icon="route.meta.icon"
        :title="route.meta.title"
      >
        <v-tooltip v-if="mini" activator="parent" location="right" :text="route.meta.title" />
      </v-list-item>
      <v-list-item
        @click.stop="toggleMiniNav()"
        :prepend-icon="mini ? 'mdi-chevron-right' : 'mdi-chevron-left'"
        title="Minimize"
      >
        <v-tooltip v-if="mini" activator="parent" location="right" text="Minimize" />
      </v-list-item>
    </v-list>
    
    <!-- Version display for single pane -->
    <div class="version-display mt-auto">
      <!-- Version display for mini nav -->
      <div v-if="mini" class="text-center">
        <v-tooltip location="right" :text="`Version: ${formatHash(currentVersion())}`">
          <template #activator="{ props }">
            <div v-bind="props" class="pa-2">
              <v-icon size="small" color="gray5">mdi-information-outline</v-icon>
            </div>
          </template>
        </v-tooltip>
      </div>
      
      <!-- Version display for expanded nav -->
      <div v-else>
        <v-divider class="mb-2" />
        <div class="px-4 pb-2">
          <v-list-item
            density="compact"
            :href="`https://github.com/Netflix/dispatch/commit/${currentVersion()}`"
            target="_blank"
            class="text-caption"
            v-if="currentVersion() && currentVersion() !== 'Unknown'"
          >
            <template #prepend>
              <v-icon size="small" color="gray5">mdi-information-outline</v-icon>
            </template>
            <v-list-item-title class="text-caption text-gray5">
              Version: {{ formatHash(currentVersion()) }}
            </v-list-item-title>
          </v-list-item>
          <div v-else class="d-flex align-center px-3 py-1">
            <v-icon size="small" color="gray5" class="mr-3">mdi-information-outline</v-icon>
            <span class="text-caption text-gray5">Version: Unknown</span>
          </div>
        </div>
      </div>
    </div>
  </v-navigation-drawer>
</template>
<script>
import { groupBy, filter } from "lodash"
import { mapState } from "vuex"
import { formatHash } from "@/filters"

export default {
  name: "AppDrawer",
  props: {
    expanded: {
      type: Boolean,
      default: true,
    },
    drawWidth: {
      type: [Number, String],
      default: "220",
    },
  },

  data: () => ({
    mini: false,
    q: "",
    showFilter: false,
  }),

  setup() {
    return { formatHash }
  },

  created() {
    this.mini = JSON.parse(localStorage.getItem("mini_nav"))
    this.$watch(
      () => this.$router.currentRoute.value.query.project,
      (val) => {
        this.showFilter = val
        if (!val) this.q = ""
      }
    )
  },

  methods: {
    toggleMiniNav() {
      this.mini = !this.mini
      localStorage.setItem("mini_nav", this.mini)
    },
  },

  computed: {
    computeLogo() {
      return "/static/m.png"
    },
    routes() {
      return this.$router.options.routes.filter((route) =>
        "menu" in route.meta ? route.meta.menu : false
      )
    },
    childrenQueryParams() {
      return this.$router.currentRoute.value.query
    },
    showChildPane() {
      if (Object.keys(this.children).length) {
        return Object.values(this.children)[0].length || this.q.length
      }
      if (this.q.length) {
        return true
      }
      return false
    },
    children() {
      let children = this.$router.options.routes.filter(
        (route) => route.path == this.$route.matched[0].path
      )[0].children

      // Filter sub-menu children
      let menuGroups = groupBy(children, function (child) {
        return child.meta.subMenu
      })

      // determine which submenu to display
      children = menuGroups[this.$route.meta.subMenu]

      // Filter children without groups
      children = filter(children, function (child) {
        return child.meta.group
      })

      // Filter children if we have a filter string
      if (this.$router.currentRoute.value.query.project) {
        let q = this.q
        if (q.length) {
          children = children.filter(function (item) {
            let metadata = item.meta.group.toLowerCase() + item.meta.title.toLowerCase()

            if (item.meta.subMenu) {
              metadata = metadata + item.meta.subMenu.toLowerCase()
            }
            return metadata.includes(q.toLowerCase())
          })
        }
      }

      children = groupBy(children, function (child) {
        return child.meta.group
      })

      return children
    },
    ...mapState("app", ["toggleDrawer", "currentVersion", "currentVersionDate"]),
  },
}
</script>

<style scoped>
.version-display {
  position: relative;
  bottom: 0;
  flex-shrink: 0;
}

.version-display .v-list-item {
  min-height: auto !important;
  padding: 4px 0 !important;
}

.version-display .v-list-item-title {
  font-size: 0.75rem !important;
  opacity: 0.7;
}

.v-navigation-drawer.flex-grow-1 {
  display: flex;
  flex-direction: column;
}

.v-list.flex-grow-1 {
  flex: 1 1 auto;
  overflow-y: auto;
}
</style>
