<template>
  <div class="student-card">
    <div class="student-header">
      <h3>{{ name }}</h3>
      <span class="year-badge">{{ year }}</span>
    </div>
    <div class="student-info">
      <p><strong>Course:</strong> {{ course }}</p>
      <p><strong>Email:</strong> {{ email }}</p>
    </div>
    <button @click="handleClick" class="btn">View Details</button>
  </div>
</template>

<script>
export default {
  name: 'StudentComponent',
  props: {
    name: {
      type: String,
      required: true
    },
    course: {
      type: String,
      required: true
    },
    year: {
      type: String,
      required: true
    },
    email: {
      type: String,
      required: true
    }
  },
  methods: {
    handleClick() {
      alert(`Student: ${this.name}\nCourse: ${this.course}\nYear: ${this.year}`)
    }
  }
}
</script>

<style scoped>
.student-card {
  background: white;
  border-radius: 8px;
  padding: 1.5rem;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  transition: transform 0.2s;
}

.student-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}

.student-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.student-header h3 {
  color: #2c3e50;
  font-size: 1.3rem;
}

.year-badge {
  background-color: #3498db;
  color: white;
  padding: 0.3rem 0.8rem;
  border-radius: 20px;
  font-size: 0.9rem;
}

.student-info {
  margin-bottom: 1rem;
}

.student-info p {
  margin: 0.5rem 0;
  color: #555;
}

.btn {
  background-color: #2ecc71;
  color: white;
  border: none;
  padding: 0.6rem 1.2rem;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
  transition: background-color 0.3s;
}

.btn:hover {
  background-color: #27ae60;
}
</style>
