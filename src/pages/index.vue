<script setup lang="ts">
import { Search, ExternalLink, Image as ImageIcon, Loader2 } from 'lucide-vue-next'

type SearchResult = {
  data: string
  images: string[]
  links: string[]
}

const searchResult = ref<SearchResult[]>([])
const query = ref('')
const isSearching = ref(false)
const hasSearched = ref(false)

const API_BASE = 'https://3nzp767ob4sd5z-8888.proxy.runpod.net'

const search = async (q: string) => {
  if (!q.trim()) return
  
  isSearching.value = true
  searchResult.value = []
  hasSearched.value = true
  
  try {
    const { data } = await useFetch(`${API_BASE}/v1/search/paulashugart?query=${encodeURIComponent(q)}&limit=100`).json<SearchResult[]>()
    const results = unref(data)
    if (results) {
      searchResult.value = results
    }
  } catch (error) {
    console.error('Search failed:', error)
  }
}

const handleSearch = () => {
  search(query.value)
}

const handleKeyup = (event: KeyboardEvent) => {
  if (event.key === 'Enter') {
    search(query.value)
  }
}
</script>

<template>
  <div class="max-w-4xl mx-auto p-6 space-y-6">
    <!-- Search Header -->
  
    <!-- Search Input -->
    <div class="relative max-w-2xl mx-auto">
      <div class="relative flex gap-2">
        <div class="relative flex-1">
          <Search class="absolute left-3 top-1/2 transform -translate-y-1/2 text-muted-foreground w-4 h-4" />
          <Input
            v-model="query"
            placeholder="Enter your search query..."
            class="pl-10 pr-4 py-3 text-lg"
            @keyup="handleKeyup"
          />
        </div>
        <Button 
          @click="handleSearch"
          :disabled="!query.trim() || isSearching"
          size="lg"
          class="px-6"
        >
          <Loader2 v-if="isSearching" class="w-4 h-4 animate-spin mr-2" />
          <Search v-else class="w-4 h-4 mr-2" />
          Search
        </Button>
      </div>
    </div>

    <!-- Loading Skeletons -->
    <div v-if="isSearching && searchResult.length === 0" class="space-y-4">
      <div v-for="i in 3" :key="i">
        <Card>
          <CardContent class="p-6">
            <Skeleton class="h-4 w-full mb-2" />
            <Skeleton class="h-4 w-3/4 mb-4" />
            <div class="flex gap-2">
              <Skeleton class="h-8 w-16" />
              <Skeleton class="h-8 w-20" />
            </div>
          </CardContent>
        </Card>
      </div>
    </div>

    <!-- No Results -->
    <div v-if="hasSearched && searchResult.length === 0 && !isSearching" 
         class="text-center py-12">
      <Search class="w-16 h-16 text-muted-foreground mx-auto mb-4" />
      <h3 class="text-lg font-semibold text-foreground mb-2">No results found</h3>
      <p class="text-muted-foreground">Try adjusting your search query</p>
    </div>

    <!-- Search Results -->
    <div v-if="searchResult.length > 0" class="space-y-4">
      <div class="flex items-center gap-2 mb-4">
        <Badge variant="secondary">
          {{ searchResult.length }} {{ searchResult.length === 1 ? 'result' : 'results' }}
        </Badge>
        <span class="text-sm text-muted-foreground">for "{{ query }}"</span>
      </div>

      <div class="grid gap-4">
        <Card 
          v-for="(item, index) in searchResult" 
          :key="index"
          class="hover:shadow-lg transition-shadow duration-200"
        >
          <CardContent class="p-6">
            <!-- Text Content -->
            <div class="mb-4">
              <p class="text-foreground leading-relaxed">{{ item.data }}</p>
            </div>

            <!-- Images Section -->
            <div v-if="item.images?.length > 0" class="mb-4">
              <div class="flex items-center gap-2 mb-3">
                <ImageIcon class="w-4 h-4 text-muted-foreground" />
                <Badge variant="outline">
                  {{ item.images.length }} {{ item.images.length === 1 ? 'image' : 'images' }}
                </Badge>
              </div>
              <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3">
                <div 
                  v-for="(image, imgIndex) in item.images" 
                  :key="imgIndex"
                  class="group relative overflow-hidden rounded-lg border border-border hover:shadow-md transition-shadow"
                >
                  <img 
                    :src="image" 
                    :alt="`Search result image ${imgIndex + 1}`"
                    class="w-full h-24 object-cover group-hover:scale-105 transition-transform duration-200"
                    loading="lazy"
                  />
                </div>
              </div>
            </div>

            <!-- URLs Section -->
            <div v-if="item.links?.length > 0" class="space-y-2">
              <div class="flex items-center gap-2 mb-3">
                <ExternalLink class="w-4 h-4 text-muted-foreground" />
                <Badge variant="outline">
                  {{ item.links.length }} {{ item.links.length === 1 ? 'link' : 'links' }}
                </Badge>
              </div>
              <div class="grid gap-2 md:grid-cols-2">
                <a
                  v-for="(url, urlIndex) in item.links"
                  :key="urlIndex"
                  :href="url"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 p-3 rounded-lg border border-border hover:bg-accent hover:text-accent-foreground transition-colors group"
                >
                  <ExternalLink class="w-4 h-4 text-muted-foreground group-hover:text-accent-foreground" />
                  <span class="text-sm truncate flex-1">{{ url }}</span>
                </a>
              </div>
            </div>
          </CardContent>
        </Card>
      </div>
    </div>
  </div>
</template>