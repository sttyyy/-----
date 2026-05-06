<template>
  <div class="smart-features">
    <!-- 智能游览增强功能区域 -->
    
    <!-- 1. 智能景点推荐卡片 -->
    <section class="smart-recommendation">
      <h2 class="section-title">
        <span class="title-icon">🎯</span>
        智能景点推荐
        <span class="smart-badge">智能</span>
      </h2>
      
      <div class="filter-controls">
        <div class="filter-group">
          <label>景点类型：</label>
          <select v-model="selectedType" @change="filterSpots">
            <option value="all">全部景点</option>
            <option value="spring">泉水景点</option>
            <option value="mountain">山岳景点</option>
            <option value="lake">湖泊景点</option>
            <option value="park">公园景点</option>
          </select>
        </div>
        
        <div class="filter-group">
          <label>推荐指数：</label>
          <div class="rating-filter">
            <button 
              v-for="rating in [5,4,3,2,1]" 
              :key="rating"
              @click="minRating = rating; filterSpots()"
              :class="{ active: minRating === rating }"
              class="rating-btn">
              {{ rating }}星+
            </button>
          </div>
        </div>
      </div>
      
      <div class="spots-grid">
        <div 
          v-for="spot in filteredSpots" 
          :key="spot.id"
          class="spot-card"
          :class="{ featured: spot.isFeatured }"
          @mouseenter="showSpotDetail(spot)"
          @mouseleave="hideSpotDetail">
          
          <div class="spot-image-container">
            <img :src="spot.image" :alt="spot.name" class="spot-image">
            <div class="spot-rating">
              <span v-for="star in 5" :key="star" class="star" :class="{ filled: star <= spot.rating }">⭐</span>
            </div>
          </div>
          
          <div class="spot-info">
            <h3>{{ spot.name }}</h3>
            <p class="spot-desc">{{ spot.description }}</p>
            <div class="spot-tags">
              <span v-for="tag in spot.tags" :key="tag" class="tag">{{ tag }}</span>
            </div>
            <div class="spot-meta">
              <span class="visitors">👥 {{ spot.visitors }}万游客</span>
              <span class="price">💰 {{ spot.price }}</span>
            </div>
          </div>
          
          <transition name="detail-fade">
            <div v-if="activeSpot === spot.id" class="spot-detail-overlay">
              <h4>{{ spot.name }}详情</h4>
              <p><strong>最佳游览时间：</strong>{{ spot.bestTime }}</p>
              <p><strong>交通指南：</strong>{{ spot.transport }}</p>
              <p><strong>特色活动：</strong>{{ spot.activities }}</p>
              <button @click="addToFavorites(spot)" class="favorite-btn">
                {{ isFavorite(spot) ? '已收藏' : '收藏景点' }}
              </button>
            </div>
          </transition>
        </div>
      </div>
    </section>
    
    <!-- 2. 互动美食地图 -->
    <section class="food-map-section">
      <h2 class="section-title">
        <span class="title-icon">🗺️</span>
        互动美食地图
        <span class="smart-badge">智能</span>
      </h2>
      
      <div class="map-container">
        <div class="map-controls">
          <input 
            type="text" 
            v-model="foodSearch" 
            placeholder="搜索美食..." 
            class="food-search"
            @input="searchFood">
          <button @click="showAllFood" class="show-all-btn">显示全部</button>
        </div>
        
        <div class="food-distribution">
          <div 
            v-for="area in foodAreas" 
            :key="area.name"
            class="food-area"
            :class="{ active: selectedArea === area.name }"
            @click="selectArea(area.name)">
            <div class="area-name">{{ area.name }}</div>
            <div class="area-count">{{ area.foodCount }}种美食</div>
          </div>
        </div>
        
        <div class="food-list">
          <div 
            v-for="food in displayedFood" 
            :key="food.name"
            class="food-item"
            :class="{ highlighted: highlightedFood === food.name }">
            <img :src="food.image" :alt="food.name" class="food-image">
            <div class="food-info">
              <h4>{{ food.name }}</h4>
              <p>{{ food.description }}</p>
              <div class="food-price">参考价格：{{ food.price }}</div>
              <div class="food-location">📍 主要区域：{{ food.location }}</div>
            </div>
            <button @click="likeFood(food)" class="like-btn" :class="{ liked: food.liked }">
              {{ food.liked ? '❤️' : '🤍' }}
            </button>
          </div>
        </div>
      </div>
    </section>
    
    <!-- 3. 实时天气与最佳游览时间 -->
    <section class="weather-section">
      <h2 class="section-title">
        <span class="title-icon">🌤️</span>
        实时游览建议
        <span class="smart-badge">智能</span>
      </h2>
      
      <div class="weather-card">
        <div class="current-weather">
          <div class="weather-icon">☀️</div>
          <div class="weather-info">
            <h3>今日天气</h3>
            <p class="temperature">{{ currentWeather.temperature }}°C</p>
            <p class="condition">{{ currentWeather.condition }}</p>
            <p class="suggestion">{{ currentWeather.suggestion }}</p>
          </div>
        </div>
        
        <div class="travel-suggestions">
          <h4>今日推荐景点</h4>
          <div class="suggestion-list">
            <div 
              v-for="suggestion in todaysSuggestions" 
              :key="suggestion.spot"
              class="suggestion-item">
              <span class="time-slot">{{ suggestion.timeSlot }}</span>
              <span class="spot-name">{{ suggestion.spot }}</span>
              <span class="reason">{{ suggestion.reason }}</span>
            </div>
          </div>
        </div>
      </div>
    </section>
    
    <!-- 4. 互动留言板 -->
    <section class="guestbook-section">
      <h2 class="section-title">
        <span class="title-icon">💬</span>
        游客留言板
        <span class="smart-badge">智能</span>
      </h2>
      
      <div class="guestbook-container">
        <div class="message-form">
          <h3>发表您的游览感想</h3>
          <form @submit.prevent="submitMessage">
            <div class="form-group">
              <input 
                type="text" 
                v-model="newMessage.name" 
                placeholder="您的昵称" 
                required>
            </div>
            <div class="form-group">
              <select v-model="newMessage.spot" required>
                <option value="">选择游览景点</option>
                <option v-for="spot in allSpots" :key="spot" :value="spot">{{ spot }}</option>
              </select>
            </div>
            <div class="form-group">
              <textarea 
                v-model="newMessage.content" 
                placeholder="分享您的游览体验..." 
                required
                rows="3"></textarea>
            </div>
            <div class="form-group">
              <div class="rating-input">
                <label>评分：</label>
                <span 
                  v-for="star in 5" 
                  :key="star"
                  @click="newMessage.rating = star"
                  class="rating-star"
                  :class="{ filled: star <= newMessage.rating }">
                  ⭐
                </span>
              </div>
            </div>
            <button type="submit" class="submit-btn">发表留言</button>
          </form>
        </div>
        
        <div class="messages-list">
          <h3>游客留言</h3>
          <div v-if="messages.length === 0" class="no-messages">
            暂无留言，成为第一个分享游览体验的人吧！
          </div>
          <div 
            v-for="message in messages" 
            :key="message.id"
            class="message-item">
            <div class="message-header">
              <span class="author">{{ message.name }}</span>
              <span class="spot">{{ message.spot }}</span>
              <span class="time">{{ formatTime(message.timestamp) }}</span>
            </div>
            <div class="message-rating">
              <span v-for="star in 5" :key="star" class="star" :class="{ filled: star <= message.rating }">⭐</span>
            </div>
            <p class="message-content">{{ message.content }}</p>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
import { ref, computed, onMounted, reactive } from 'vue'

export default {
  name: 'JinanWebsite',
  setup() {
    // 景点数据
    const spots = ref([
      {
        id: 1,
        name: '趵突泉',
        image: '../images/趵突泉1.jpg',
        description: '天下第一泉，济南三大名胜之一',
        type: 'spring',
        rating: 5,
        visitors: 120,
        price: '40元',
        tags: ['5A景区', '名泉', '历史名胜'],
        isFeatured: true,
        bestTime: '春秋两季',
        transport: '乘坐K109路公交车直达',
        activities: '赏泉、品茶、摄影'
      },
      {
        id: 2,
        name: '大明湖',
        image: '../images/大明湖1.jpg',
        description: '优美秀丽水色澄碧，济南天然璀璨明珠',
        type: 'lake',
        rating: 5,
        visitors: 200,
        price: '免费',
        tags: ['5A景区', '湖泊', '园林'],
        isFeatured: true,
        bestTime: '夏季荷花盛开时',
        transport: '乘坐K11、K41、K109路',
        activities: '游船、观荷、赏鱼'
      },
      {
        id: 3,
        name: '千佛山',
        image: '../images/千佛山1.jpg',
        description: '济南三大名胜之一，佛教文化圣地',
        type: 'mountain',
        rating: 4,
        visitors: 80,
        price: '30元',
        tags: ['4A景区', '佛教文化', '登山'],
        bestTime: '秋季登高望远',
        transport: '乘坐K64路公交车',
        activities: '登山、拜佛、观景'
      },
      {
        id: 4,
        name: '超然楼',
        image: '../images/超然楼1.jpg',
        description: '江北第一楼，历史悠久的建筑瑰宝',
        type: 'park',
        rating: 4,
        visitors: 60,
        price: '10元',
        tags: ['历史建筑', '登高望远', '文化景观'],
        isFeatured: true,
        bestTime: '傍晚观夜景',
        transport: '步行可达大明湖',
        activities: '登楼、摄影、观夜景'
      },
      {
        id: 5,
        name: '红叶谷',
        image: '../images/红叶谷1.jpg',
        description: '景色优美的天然氧吧，秋季赏红叶胜地',
        type: 'park',
        rating: 4,
        visitors: 45,
        price: '80元',
        tags: ['自然风光', '度假', '摄影'],
        bestTime: '10-11月红叶季',
        transport: '旅游专线车',
        activities: '赏红叶、森林浴、摄影'
      },
      {
        id: 6,
        name: '五龙潭',
        image: '../images/五龙潭.jpg',
        description: '国家5A级景区，清澈如镜的泉水潭',
        type: 'spring',
        rating: 4,
        visitors: 55,
        price: '5元',
        tags: ['5A景区', '泉水', '休闲'],
        bestTime: '夏季清凉避暑',
        transport: '乘坐K5路公交车',
        activities: '赏泉、休憩、品茶'
      },
      {
        id: 7,
        name: '九如山',
        image: '../images/九如山1.jpg',
        description: '群山环绕峰峦连绵，自然风光秀丽',
        type: 'mountain',
        rating: 3,
        visitors: 35,
        price: '120元',
        tags: ['自然风光', '山水', '度假'],
        bestTime: '夏季避暑，秋季观景',
        transport: '旅游专线或自驾',
        activities: '登山、露营、观瀑'
      },
      {
        id: 8,
        name: '黑虎泉',
        image: '../images/黑虎泉.jpg',
        description: '济南四大泉群之一，气势磅礴',
        type: 'spring',
        rating: 4,
        visitors: 70,
        price: '免费',
        tags: ['名泉', '免费景点', '休闲'],
        bestTime: '春夏秋季',
        transport: '乘坐5路公交车',
        activities: '赏泉、打水、散步'
      }
    ])
    
    // 美食数据
    const foodItems = ref([
      {
        name: '荷花酥',
        image: '../images/荷花酥.png',
        description: '精选猪油，面粉，莲蓉，包制炸制成型，口感酥脆，造型逼真。',
        price: '15-25元',
        location: '历下区',
        liked: false
      },
      {
        name: '趵突腾空',
        image: 'http://www.txdyq.cn/uploadfile/2018/0801/20180801040250914.png',
        description: '趵突泉微缩景观，仙气逼人。',
        price: '20-30元',
        location: '历下区',
        liked: false
      },
      {
        name: '姜拌脆藕',
        image: 'http://www.txdyq.cn/uploadfile/2018/0801/20180801040222516.png',
        description: '口味清淡，脆嫩爽口',
        price: '12-18元',
        location: '市中区',
        liked: false
      },
      {
        name: '富临烤鸭',
        image: 'http://www.txdyq.cn/uploadfile/2018/0801/20180801040339700.png',
        description: '与北京烤鸭看似差不多，但脆皮的味道更为香脆。',
        price: '88-128元',
        location: '历城区',
        liked: false
      },
      {
        name: '奶汤蒲菜',
        image: 'http://www.txdyq.cn/uploadfile/2018/0801/20180801040412965.png',
        description: '用奶汤和蒲菜烹制成的"奶汤蒲菜"，汤呈乳白色，蒲菜脆嫩鲜香倍增，入口清淡味美。',
        price: '38-58元',
        location: '天桥区',
        liked: false
      },
      {
        name: '芙蓉湖虾仁',
        image: 'http://www.txdyq.cn/uploadfile/2018/0801/20180801040304801.png',
        description: '此菜精选白云湖鲜活青虾，剥壳取肉，配以山鸡蛋蛋清，采用传统软炒技法炒至而成。',
        price: '68-98元',
        location: '历下区',
        liked: false
      },
      {
        name: '茶香鲍鱼盅',
        image: 'http://www.txdyq.cn/uploadfile/2018/0801/20180801040349344.png',
        description: '此菜取黑虎泉水，济南当地产莲子，灵岩茶为主要原料，配以胶东野生鲍鱼。',
        price: '168-228元',
        location: '高新区',
        liked: false
      }
    ])
    
    // 响应式状态
    const selectedType = ref('all')
    const minRating = ref(3)
    const activeSpot = ref(null)
    const favorites = ref([])
    const foodSearch = ref('')
    const selectedArea = ref('')
    const highlightedFood = ref('')
    const messages = ref([])
    
    // 留言表单
    const newMessage = reactive({
      name: '',
      spot: '',
      content: '',
      rating: 5
    })
    
    // 天气数据
    const currentWeather = reactive({
      temperature: 22,
      condition: '晴朗',
      suggestion: '适合户外游览，建议做好防晒'
    })
    
    // 计算属性
    const filteredSpots = computed(() => {
      return spots.value.filter(spot => {
        const typeMatch = selectedType.value === 'all' || spot.type === selectedType.value
        const ratingMatch = spot.rating >= minRating.value
        return typeMatch && ratingMatch
      })
    })
    
    const foodAreas = computed(() => {
      const areas = {}
      foodItems.value.forEach(food => {
        if (!areas[food.location]) {
          areas[food.location] = { name: food.location, foodCount: 0 }
        }
        areas[food.location].foodCount++
      })
      return Object.values(areas)
    })
    
    const displayedFood = computed(() => {
      let filtered = foodItems.value
      
      if (foodSearch.value) {
        filtered = filtered.filter(food => 
          food.name.toLowerCase().includes(foodSearch.value.toLowerCase()) ||
          food.description.toLowerCase().includes(foodSearch.value.toLowerCase())
        )
      }
      
      if (selectedArea.value) {
        filtered = filtered.filter(food => food.location === selectedArea.value)
      }
      
      return filtered
    })
    
    const todaysSuggestions = computed(() => [
      { timeSlot: '上午9:00-11:00', spot: '趵突泉', reason: '光线最佳，人流量相对较少' },
      { timeSlot: '下午14:00-16:00', spot: '大明湖', reason: '午后阳光正好，适合泛舟' },
      { timeSlot: '傍晚17:00-19:00', spot: '超然楼', reason: '观赏夕阳和夜景的黄金时间' }
    ])
    
    const allSpots = computed(() => spots.value.map(spot => spot.name))
    
    // 方法
    const filterSpots = () => {
      // filter逻辑已在computed中处理
    }
    
    const showSpotDetail = (spot) => {
      activeSpot.value = spot.id
    }
    
    const hideSpotDetail = () => {
      activeSpot.value = null
    }
    
    const addToFavorites = (spot) => {
      const index = favorites.value.findIndex(f => f.id === spot.id)
      if (index === -1) {
        favorites.value.push(spot)
      } else {
        favorites.value.splice(index, 1)
      }
    }
    
    const isFavorite = (spot) => {
      return favorites.value.some(f => f.id === spot.id)
    }
    
    const searchFood = () => {
      // search逻辑已在computed中处理
    }
    
    const showAllFood = () => {
      foodSearch.value = ''
      selectedArea.value = ''
    }
    
    const selectArea = (areaName) => {
      selectedArea.value = selectedArea.value === areaName ? '' : areaName
    }
    
    const likeFood = (food) => {
      food.liked = !food.liked
    }
    
    const submitMessage = () => {
      const message = {
        ...newMessage,
        id: Date.now(),
        timestamp: new Date()
      }
      messages.value.unshift(message)
      
      // 重置表单
      newMessage.name = ''
      newMessage.spot = ''
      newMessage.content = ''
      newMessage.rating = 5
    }
    
    const formatTime = (timestamp) => {
      const date = new Date(timestamp)
      return `${date.getMonth() + 1}/${date.getDate()} ${date.getHours()}:${date.getMinutes().toString().padStart(2, '0')}`
    }
    
    onMounted(() => {
      // 模拟实时天气更新
      setInterval(() => {
        const temps = [18, 20, 22, 25, 28, 30]
        const conditions = ['晴朗', '多云', '阴天', '微风']
        const suggestions = [
          '适合户外游览，建议做好防晒',
          '天气舒适，适合长时间游览',
          '天气凉爽，建议穿长袖',
          '微风徐徐，适合户外散步'
        ]
        
        const index = Math.floor(Math.random() * temps.length)
        currentWeather.temperature = temps[index]
        currentWeather.condition = conditions[index]
        currentWeather.suggestion = suggestions[index]
      }, 30000) // 每30秒更新一次
    })
    
    return {
      spots,
      foodItems,
      selectedType,
      minRating,
      activeSpot,
      favorites,
      foodSearch,
      selectedArea,
      highlightedFood,
      messages,
      newMessage,
      currentWeather,
      filteredSpots,
      foodAreas,
      displayedFood,
      todaysSuggestions,
      allSpots,
      filterSpots,
      showSpotDetail,
      hideSpotDetail,
      addToFavorites,
      isFavorite,
      searchFood,
      showAllFood,
      selectArea,
      likeFood,
      submitMessage,
      formatTime
    }
  }
}
</script>

<style scoped>
.smart-features {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  background: #f8f9fa;
  border-radius: 15px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.1);
}

.section-title {
  font-size: 28px;
  color: #2c5aa0;
  margin-bottom: 30px;
  text-align: center;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}

.title-icon {
  font-size: 32px;
}

.smart-badge {
  background: linear-gradient(135deg, #42d392, #2c5aa0);
  color: white;
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 14px;
  font-weight: bold;
}

/* 智能景点推荐 */
.smart-recommendation {
  margin-bottom: 50px;
}

.filter-controls {
  display: flex;
  gap: 30px;
  margin-bottom: 30px;
  justify-content: center;
  flex-wrap: wrap;
}

.filter-group {
  display: flex;
  align-items: center;
  gap: 10px;
}

.filter-group label {
  font-weight: bold;
  color: #333;
}

.filter-group select {
  padding: 8px 15px;
  border: 2px solid #ddd;
  border-radius: 8px;
  font-size: 14px;
}

.rating-filter {
  display: flex;
  gap: 5px;
}

.rating-btn {
  padding: 5px 10px;
  border: 1px solid #ddd;
  background: white;
  border-radius: 5px;
  cursor: pointer;
  font-size: 12px;
  transition: all 0.3s ease;
}

.rating-btn.active {
  background: #2c5aa0;
  color: white;
  border-color: #2c5aa0;
}

.spots-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 25px;
}

.spot-card {
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  position: relative;
  cursor: pointer;
}

.spot-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(0,0,0,0.15);
}

.spot-card.featured {
  border: 2px solid gold;
}

.spot-image-container {
  position: relative;
  height: 200px;
  overflow: hidden;
}

.spot-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.spot-card:hover .spot-image {
  transform: scale(1.05);
}

.spot-rating {
  position: absolute;
  top: 10px;
  right: 10px;
  background: rgba(255,255,255,0.9);
  padding: 5px 10px;
  border-radius: 20px;
  font-size: 12px;
}

.star {
  color: #ddd;
  font-size: 12px;
}

.star.filled {
  color: gold;
}

.spot-info {
  padding: 20px;
}

.spot-info h3 {
  color: #2c5aa0;
  margin-bottom: 10px;
  font-size: 18px;
}

.spot-desc {
  color: #666;
  margin-bottom: 15px;
  line-height: 1.5;
}

.spot-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 15px;
}

.tag {
  background: #e3f2fd;
  color: #1976d2;
  padding: 3px 10px;
  border-radius: 12px;
  font-size: 12px;
}

.spot-meta {
  display: flex;
  justify-content: space-between;
  color: #666;
  font-size: 14px;
}

.spot-detail-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0,0,0,0.9);
  color: white;
  padding: 20px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.favorite-btn {
  background: #ff6b6b;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 8px;
  cursor: pointer;
  margin-top: 15px;
  align-self: flex-start;
}

/* 互动美食地图 */
.food-map-section {
  margin-bottom: 50px;
}

.map-controls {
  display: flex;
  gap: 15px;
  margin-bottom: 25px;
  justify-content: center;
}

.food-search {
  padding: 10px 15px;
  border: 2px solid #ddd;
  border-radius: 8px;
  width: 250px;
}

.show-all-btn {
  padding: 10px 20px;
  background: #2c5aa0;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}

.food-distribution {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-bottom: 25px;
  flex-wrap: wrap;
}

.food-area {
  background: white;
  padding: 15px 20px;
  border-radius: 10px;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 2px solid transparent;
}

.food-area:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
}

.food-area.active {
  border-color: #2c5aa0;
  background: #e3f2fd;
}

.area-name {
  font-weight: bold;
  color: #333;
}

.area-count {
  color: #666;
  font-size: 12px;
}

.food-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 20px;
}

.food-item {
  background: white;
  border-radius: 10px;
  padding: 15px;
  display: flex;
  gap: 15px;
  align-items: center;
  transition: all 0.3s ease;
  position: relative;
}

.food-item:hover {
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
}

.food-item.highlighted {
  border: 2px solid #ff6b6b;
  background: #fff5f5;
}

.food-image {
  width: 80px;
  height: 80px;
  object-fit: cover;
  border-radius: 8px;
}

.food-info {
  flex: 1;
}

.food-info h4 {
  color: #2c5aa0;
  margin-bottom: 5px;
}

.food-info p {
  color: #666;
  font-size: 14px;
  margin-bottom: 5px;
}

.food-price {
  color: #ff6b6b;
  font-weight: bold;
  font-size: 14px;
}

.food-location {
  color: #999;
  font-size: 12px;
}

.like-btn {
  background: none;
  border: none;
  font-size: 20px;
  cursor: pointer;
  padding: 5px;
}

/* 实时天气 */
.weather-section {
  margin-bottom: 50px;
}

.weather-card {
  background: white;
  border-radius: 15px;
  padding: 30px;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
}

.current-weather {
  display: flex;
  align-items: center;
  gap: 20px;
}

.weather-icon {
  font-size: 60px;
}

.temperature {
  font-size: 36px;
  font-weight: bold;
  color: #ff6b6b;
}

.condition {
  font-size: 18px;
  color: #666;
}

.suggestion {
  color: #4caf50;
  font-weight: bold;
}

.travel-suggestions h4 {
  color: #2c5aa0;
  margin-bottom: 15px;
}

.suggestion-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.suggestion-item {
  display: flex;
  justify-content: space-between;
  padding: 10px;
  background: #f8f9fa;
  border-radius: 8px;
  align-items: center;
}

.time-slot {
  font-weight: bold;
  color: #ff6b6b;
  min-width: 120px;
}

.spot-name {
  color: #2c5aa0;
  font-weight: bold;
  flex: 1;
  text-align: center;
}

.reason {
  color: #666;
  font-size: 14px;
  flex: 2;
}

/* 留言板 */
.guestbook-section {
  margin-bottom: 50px;
}

.guestbook-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
}

.message-form {
  background: white;
  padding: 25px;
  border-radius: 15px;
}

.message-form h3 {
  color: #2c5aa0;
  margin-bottom: 20px;
  text-align: center;
}

.form-group {
  margin-bottom: 15px;
}

.form-group input,
.form-group select,
.form-group textarea {
  width: 100%;
  padding: 10px;
  border: 2px solid #ddd;
  border-radius: 8px;
  font-size: 14px;
}

.rating-input {
  display: flex;
  align-items: center;
  gap: 10px;
}

.rating-star {
  cursor: pointer;
  font-size: 20px;
  color: #ddd;
  transition: color 0.3s ease;
}

.rating-star.filled {
  color: gold;
}

.submit-btn {
  width: 100%;
  padding: 12px;
  background: #2c5aa0;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
  font-weight: bold;
}

.messages-list {
  background: white;
  padding: 25px;
  border-radius: 15px;
  max-height: 600px;
  overflow-y: auto;
}

.messages-list h3 {
  color: #2c5aa0;
  margin-bottom: 20px;
  text-align: center;
}

.no-messages {
  text-align: center;
  color: #999;
  padding: 40px;
}

.message-item {
  margin-bottom: 20px;
  padding: 15px;
  background: #f8f9fa;
  border-radius: 10px;
}

.message-header {
  display: flex;
  justify-content: space-between;
  margin-bottom: 10px;
  font-size: 14px;
}

.author {
  font-weight: bold;
  color: #2c5aa0;
}

.spot {
  color: #666;
}

.time {
  color: #999;
}

.message-rating {
  margin-bottom: 10px;
}

.message-content {
  color: #333;
  line-height: 1.5;
}

/* 动画效果 */
.detail-fade-enter-active,
.detail-fade-leave-active {
  transition: opacity 0.3s ease;
}

.detail-fade-enter-from,
.detail-fade-leave-to {
  opacity: 0;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .smart-features {
    padding: 15px;
  }
  
  .section-title {
    font-size: 24px;
  }
  
  .filter-controls {
    flex-direction: column;
    align-items: center;
  }
  
  .spots-grid {
    grid-template-columns: 1fr;
  }
  
  .weather-card,
  .guestbook-container {
    grid-template-columns: 1fr;
  }
  
  .food-list {
    grid-template-columns: 1fr;
  }
  
  .suggestion-item {
    flex-direction: column;
    align-items: flex-start;
    gap: 5px;
  }
}
</style>