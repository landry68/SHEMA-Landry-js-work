<template>
  <div class="app">

    <!-- Sidebar -->
    <aside class="sidebar">

      <h1>L3SOD C</h1>
      <p class="sub">Class Timetable</p>

      <div
        v-for="day in days"
        :key="day"
        class="day-card"
        :class="{ active: selectedDay === day }"
        @click="selectedDay = day"
      >
        {{ day }}
      </div>

    </aside>

    <!-- Main -->
    <main class="main">

      <!-- Header -->
      <div class="header">

        <div>
          <h2>{{ selectedDay }}</h2>
          <p>Student Timetable Dashboard</p>
        </div>

        <div class="header-right">

          <div class="time-box">
            {{ currentTime }}
          </div>

          <button
            class="dark-btn"
            @click="toggleDarkMode"
          >
            {{ darkMode ? 'Light Mode' : 'Dark Mode' }}
          </button>

        </div>

      </div>

      <!-- Stats -->
      <div class="stats">

        <div class="stat-card">
          <h3>{{ timetable[selectedDay].length }}</h3>
          <p>Classes</p>
        </div>

        <div class="stat-card">
          <h3>{{ activities[selectedDay].length }}</h3>
          <p>Activities</p>
        </div>

        <div class="stat-card">
          <h3>{{ completedActivities }}</h3>
          <p>Completed</p>
        </div>

      </div>

      <!-- Timetable -->
      <div class="card">

        <div class="card-header">
          <h3>Today's Timetable</h3>
        </div>

        <div
          class="class-card"
          v-for="(item, index) in timetable[selectedDay]"
          :key="index"
        >

          <div>
            <h4>{{ item.subject }}</h4>
            <p>{{ item.time }}</p>
          </div>

          <button class="open-btn">
            View
          </button>

        </div>

      </div>

      <!-- Activities -->
      <div class="card">

        <div class="card-header">
          <h3>Daily Activities</h3>
        </div>

        <div
          class="activity"
          v-for="(activity, index) in activities[selectedDay]"
          :key="index"
        >

          <input
            type="checkbox"
            v-model="activity.done"
          />

          <span
            :class="{ completed: activity.done }"
          >
            {{ activity.text }}
          </span>

        </div>

      </div>

    </main>

  </div>
</template>

<script>
export default {

  data() {
    return {

      selectedDay: "Monday",
      currentTime: "",
      darkMode: false,

      days: [
        "Monday",
        "Tuesday",
        "Wednesday",
        "Thursday",
        "Friday"
      ],

      timetable: {

        Monday: [
          {
            subject: "DGV",
            time: "8:00 - 10:00"
          },
          {
            subject: "PHY",
            time: "10:30 - 12:00"
          },
          {
            subject: "DJF Practical",
            time: "1:00 - 2:00"
          },
          {
            subject: "GO",
            time: "2:00 - 3:00"
          }
        ],

        Tuesday: [
          {
            subject: "VC",
            time: "8:00 - 10:00"
          },
          {
            subject: "DL",
            time: "10:30 - 12:00"
          },
          {
            subject: "VC Practical",
            time: "1:00 - 2:00"
          }
        ],

        Wednesday: [
          {
            subject: "MATH",
            time: "8:00 - 10:00"
          },
          {
            subject: "UI/UX",
            time: "10:30 - 12:00"
          },
          {
            subject: "DJF Practical",
            time: "1:00 - 2:00"
          }
        ],

        Thursday: [
          {
            subject: "DGV",
            time: "8:00 - 10:00"
          },
          {
            subject: "UI/UX",
            time: "10:30 - 12:00"
          },
          {
            subject: "FR",
            time: "1:00 - 2:00"
          }
        ],

        Friday: [
          {
            subject: "DJF",
            time: "8:00 - 10:00"
          },
          {
            subject: "MATH",
            time: "10:30 - 12:00"
          },
          {
            subject: "PROJECT WORK",
            time: "1:00 - 2:00"
          }
        ]
      },

      activities: {

        Monday: [
          {
            text: "Complete DGV assignment",
            done: false
          },
          {
            text: "Revise Physics notes",
            done: false
          },
          {
            text: "Practice coding",
            done: false
          }
        ],

        Tuesday: [
          {
            text: "Read VC notes",
            done: false
          },
          {
            text: "UI practice",
            done: false
          },
          {
            text: "Exercise for 30 mins",
            done: false
          }
        ],

        Wednesday: [
          {
            text: "Math revision",
            done: false
          },
          {
            text: "Research UI ideas",
            done: false
          },
          {
            text: "Group discussion",
            done: false
          }
        ],

        Thursday: [
          {
            text: "Database project work",
            done: false
          },
          {
            text: "Frontend coding",
            done: false
          },
          {
            text: "Review notes",
            done: false
          }
        ],

        Friday: [
          {
            text: "Finish assignments",
            done: false
          },
          {
            text: "Update portfolio",
            done: false
          },
          {
            text: "Prepare next week",
            done: false
          }
        ]
      }
    }
  },

  computed: {

    completedActivities() {
      return this.activities[this.selectedDay]
        .filter(activity => activity.done).length
    }

  },

  mounted() {

    this.updateClock()

    setInterval(() => {
      this.updateClock()
    }, 1000)

  },

  methods: {

    updateClock() {
      const now = new Date()
      this.currentTime = now.toLocaleTimeString()
    },

    toggleDarkMode() {

      this.darkMode = !this.darkMode

      if (this.darkMode) {
        document.body.classList.add("dark")
      } else {
        document.body.classList.remove("dark")
      }

    }

  }

}
</script>

<style>

*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:Arial, sans-serif;
}

body{
  background:#f1f5f9;
}

.app{
  display:flex;
  min-height:100vh;
}

/* SIDEBAR */

.sidebar{
  width:250px;
  background:white;
  padding:30px 20px;
  border-right:1px solid #e2e8f0;
}

.sidebar h1{
  font-size:32px;
  color:#0f172a;
}

.sub{
  color:gray;
  margin-bottom:30px;
}

.day-card{
  padding:15px;
  margin-bottom:12px;
  border-radius:12px;
  background:#f8fafc;
  cursor:pointer;
  transition:0.2s;
}

.day-card:hover{
  background:#e2e8f0;
}

.active{
  background:#2563eb;
  color:white;
}

/* MAIN */

.main{
  flex:1;
  padding:30px;
}

/* HEADER */

.header{
  display:flex;
  justify-content:space-between;
  align-items:center;
  margin-bottom:30px;
}

.header h2{
  font-size:30px;
  color:#0f172a;
}

.header p{
  color:gray;
}

.header-right{
  display:flex;
  align-items:center;
  gap:15px;
}

.time-box{
  background:white;
  padding:14px 20px;
  border-radius:12px;
  border:1px solid #e2e8f0;
  font-weight:bold;
}

.dark-btn{
  border:none;
  padding:12px 18px;
  border-radius:10px;
  background:#0f172a;
  color:white;
  cursor:pointer;
  transition:0.2s;
}

.dark-btn:hover{
  opacity:0.9;
}

/* STATS */

.stats{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(180px,1fr));
  gap:20px;
  margin-bottom:30px;
}

.stat-card{
  background:white;
  padding:25px;
  border-radius:18px;
  border:1px solid #e2e8f0;
}

.stat-card h3{
  font-size:35px;
  color:#2563eb;
  margin-bottom:10px;
}

/* CARDS */

.card{
  background:white;
  border-radius:20px;
  padding:25px;
  border:1px solid #e2e8f0;
  margin-bottom:25px;
}

.card-header{
  margin-bottom:20px;
}

.card-header h3{
  color:#0f172a;
}

/* CLASS CARD */

.class-card{
  display:flex;
  justify-content:space-between;
  align-items:center;
  background:#f8fafc;
  padding:18px;
  border-radius:12px;
  margin-bottom:12px;
  transition:0.2s;
}

.class-card:hover{
  transform:scale(1.01);
}

.class-card h4{
  margin-bottom:5px;
  color:#0f172a;
}

.class-card p{
  color:gray;
}

.open-btn{
  border:none;
  background:#2563eb;
  color:white;
  padding:10px 18px;
  border-radius:10px;
  cursor:pointer;
}

/* ACTIVITIES */

.activity{
  display:flex;
  align-items:center;
  gap:14px;
  background:#f8fafc;
  padding:15px;
  border-radius:10px;
  margin-bottom:10px;
}

.completed{
  text-decoration:line-through;
  color:gray;
}

/* DARK MODE */

body.dark{
  background:#0f172a;
}

body.dark .sidebar{
  background:#1e293b;
  border-color:#334155;
}

body.dark .sidebar h1,
body.dark .header h2,
body.dark .card-header h3,
body.dark .class-card h4{
  color:white;
}

body.dark .sub,
body.dark .header p,
body.dark .class-card p{
  color:#cbd5e1;
}

body.dark .day-card,
body.dark .card,
body.dark .stat-card,
body.dark .time-box,
body.dark .activity,
body.dark .class-card{
  background:#1e293b;
  border-color:#334155;
  color:white;
}

body.dark .day-card:hover{
  background:#334155;
}

body.dark .main{
  background:#0f172a;
}

/* RESPONSIVE */

@media(max-width:900px){

  .app{
    flex-direction:column;
  }

  .sidebar{
    width:100%;
  }

  .header{
    flex-direction:column;
    align-items:flex-start;
    gap:15px;
  }

}

</style>