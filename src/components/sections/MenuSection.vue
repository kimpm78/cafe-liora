<script setup lang="ts">
import { Coffee, Croissant, Utensils } from '@lucide/vue'
import { computed, ref } from 'vue'
import MenuFilterTabs from '@/components/ui/MenuFilterTabs.vue'

type MenuItem = {
  name: string
  price: string
  image: string
  text: string
}

const menus: MenuItem[] = [
  {
    name: 'アボカド・タルティーヌ',
    price: '¥1,400',
    image:
      'https://images.unsplash.com/photo-1525351484163-7529414344d8?auto=format&fit=crop&w=900&q=85',
    text: '自家製古代小麦のサワードウに、アボカドペーストと季節野菜を重ねて。',
  },
  {
    name: 'リコッタ・パンケーキ',
    price: '¥1,600',
    image:
      'https://images.unsplash.com/photo-1528207776546-365bb710ee93?auto=format&fit=crop&w=900&q=85',
    text: 'ふわりと焼いた生地に、発酵バターとベリー、メープルシロップを添えて。',
  },
  {
    name: '発酵バターのクロワッサン',
    price: '¥450',
    image:
      'https://images.unsplash.com/photo-1555507036-ab1f4038808a?auto=format&fit=crop&w=600&q=85',
    text: '3日かけて折り込んだ生地。軽やかな層と香りを楽しめます。',
  },
  {
    name: 'ハーブ・グリルドチーズ',
    price: '¥1,500',
    image:
      'https://images.unsplash.com/photo-1528735602780-2552fd46c7af?auto=format&fit=crop&w=600&q=85',
    text: '熟成チーズとハーブをカンパーニュで挟み、厚切りに焼き上げました。',
  },
  {
    name: 'ローストターキー・クラブ',
    price: '¥1,650',
    image:
      'https://images.unsplash.com/photo-1553909489-cd47e0907980?auto=format&fit=crop&w=600&q=85',
    text: '自家製ローストターキー、アップルウッドベーコン、エアルームトマト。',
  },
]

const mainMenuGroups = [
  {
    category: 'Coffee',
    subtitle: '丁寧に淹れる、香りの一杯',
    icon: Coffee,
    items: [
      { name: 'ハンドドリップコーヒー', price: '¥600', text: '季節の豆を浅煎りから深煎りまで。' },
      { name: 'カフェラテ', price: '¥650', text: 'なめらかなミルクとエスプレッソ。' },
      { name: '自家製レモネード', price: '¥620', text: 'きび砂糖で仕込んだ爽やかな一杯。' },
    ],
  },
  {
    category: 'Bread & Pastry',
    subtitle: '毎朝焼き上げる定番の味',
    icon: Croissant,
    items: [
      { name: '石窯カンパーニュ', price: '¥520', text: '外は香ばしく、中はしっとり。' },
      { name: 'パン・オ・ショコラ', price: '¥550', text: 'ビターショコラを包んだクラシック。' },
      { name: '季節果実のデニッシュ', price: '¥680', text: '旬の果実と軽やかなカスタード。' },
    ],
  },
  {
    category: 'Lunch Plate',
    subtitle: 'ゆっくり過ごす昼のプレート',
    icon: Utensils,
    items: [
      { name: 'スープとパンのセット', price: '¥1,200', text: '日替わりスープと焼きたてパン。' },
      { name: 'ロースト野菜プレート', price: '¥1,450', text: 'ハーブオイルで仕上げる季節野菜。' },
      { name: 'キッシュプレート', price: '¥1,500', text: 'サラダと小さな焼き菓子付き。' },
    ],
  },
]

const activeMenuCategory = ref('all')

const menuFilterTabs = computed(() => [
  { label: 'すべて', value: 'all' },
  ...mainMenuGroups.map((group) => ({
    label: group.category,
    value: group.category,
  })),
])

const filteredMainMenuGroups = computed(() => {
  if (activeMenuCategory.value === 'all') {
    return mainMenuGroups
  }

  return mainMenuGroups.filter((group) => group.category === activeMenuCategory.value)
})
</script>

<template>
  <section id="menu" class="menu section-anchor scroll-reveal">
    <div class="section-heading">
      <p class="eyebrow">Seasonal Menu</p>
      <h2>季節のおすすめ</h2>
      <p>朝のペイストリーから満足感のあるランチ、こだわりのコーヒーまで。</p>
    </div>

    <div class="chef-picks">
      <article v-for="item in menus.slice(0, 2)" :key="item.name" class="pick-card">
        <img :src="item.image" :alt="item.name" />
        <div>
          <h3>{{ item.name }}</h3>
          <strong>{{ item.price }}</strong>
          <p>{{ item.text }}</p>
        </div>
      </article>
    </div>

    <div class="menu-list">
      <article v-for="item in menus.slice(2)" :key="item.name" class="menu-item">
        <img :src="item.image" :alt="item.name" />
        <div>
          <h3>{{ item.name }}</h3>
          <strong>{{ item.price }}</strong>
          <p>{{ item.text }}</p>
        </div>
      </article>
    </div>

    <div class="main-menu">
      <div class="main-menu__heading">
        <p class="eyebrow">Main Menu</p>
        <h2>定番メニュー</h2>
        <p>朝から夕方まで、いつ来ても楽しめるCafe Lioraのベーシック。</p>
      </div>

      <MenuFilterTabs
        :tabs="menuFilterTabs"
        :active-value="activeMenuCategory"
        @select="activeMenuCategory = $event"
      />

      <TransitionGroup name="menu-card" tag="div" class="main-menu__grid">
        <article
          v-for="group in filteredMainMenuGroups"
          :key="group.category"
          class="main-menu-card"
        >
          <div class="main-menu-card__top">
            <component
              :is="group.icon"
              class="main-menu-card__icon"
              :size="30"
              :stroke-width="1.7"
              aria-hidden="true"
            />
            <div>
              <h3>{{ group.category }}</h3>
              <p>{{ group.subtitle }}</p>
            </div>
          </div>

          <ul>
            <li v-for="item in group.items" :key="item.name">
              <div>
                <span>{{ item.name }}</span>
                <p>{{ item.text }}</p>
              </div>
              <strong>{{ item.price }}</strong>
            </li>
          </ul>
        </article>
      </TransitionGroup>
    </div>
  </section>
</template>
