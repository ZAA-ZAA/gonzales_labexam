<template>
  <div class="students-page">
    <div class="container">
      <h2>Student Directory</h2>
      
      <!-- Loading State -->
      <div v-if="loading" class="loading">
        <div class="spinner"></div>
        <p>Loading students...</p>
      </div>
      
      <!-- Error State -->
      <div v-else-if="error" class="error">
        <p>❌ {{ error }}</p>
        <button @click="fetchStudents" class="retry-btn">Retry</button>
      </div>
      
      <!-- Students List -->
      <div v-else class="students-grid">
        <StudentComponent
          v-for="student in students"
          :key="student.id"
          :name="student.name"
          :course="student.course"
          :year="student.year"
          :email="student.email"
        />
      </div>
    </div>
  </div>
</template>

<script>
import StudentComponent from '../components/StudentComponent.vue'

export default {
  name: 'Students',
  components: {
    StudentComponent
  },
  data() {
    return {
      students: [],
      loading: false,
      error: null
    }
  },
  mounted() {
    this.fetchStudents()
  },
  methods: {
    async fetchStudents() {
      this.loading = true
      this.error = null
      
      try {
        // Fetch data from JSONPlaceholder API
        const response = await fetch('https://jsonplaceholder.typicode.com/users')
        
        if (!response.ok) {
          throw new Error('Failed to fetch students')
        }
        
        const users = await response.json()
        
        // Transform API data to student format
        this.students = users.map(user => ({
          id: user.id,
          name: user.name,
          email: user.email,
          course: this.getRandomCourse(),
          year: this.getRandomYear()
        }))
      } catch (err) {
        this.error = err.message || 'An error occurred while fetching students'
      } finally {
        this.loading = false
      }
    },
    getRandomCourse() {
      const courses = [
        'Computer Science',
        'Information Technology',
        'Software Engineering',
        'Data Science',
        'Cybersecurity'
      ]
      return courses[Math.floor(Math.random() * courses.length)]
    },
    getRandomYear() {
      const years = ['1st Year', '2nd Year', '3rd Year', '4th Year']
      return years[Math.floor(Math.random() * years.length)]
    }
  }
}
</script>

<style scoped>
.students-page {
  padding: 2rem 0;
  min-height: calc(100vh - 100px);
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
}

h2 {
  color: #2c3e50;
  font-size: 2rem;
  margin-bottom: 2rem;
  text-align: center;
}

.loading {
  text-align: center;
  padding: 3rem;
}

.spinner {
  border: 4px solid #f3f3f3;
  border-top: 4px solid #3498db;
  border-radius: 50%;
  width: 50px;
  height: 50px;
  animation: spin 1s linear infinite;
  margin: 0 auto 1rem;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.loading p {
  color: #666;
  font-size: 1.1rem;
}

.error {
  text-align: center;
  padding: 3rem;
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.error p {
  color: #e74c3c;
  font-size: 1.2rem;
  margin-bottom: 1rem;
}

.retry-btn {
  background-color: #3498db;
  color: white;
  border: none;
  padding: 0.8rem 1.5rem;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
  transition: background-color 0.3s;
}

.retry-btn:hover {
  background-color: #2980b9;
}

.students-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 1.5rem;
}
</style>
