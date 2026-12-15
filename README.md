# git_lab03
package com.example.demo;

import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.concurrent.atomic.AtomicLong;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@CrossOrigin(origins = {"http://localhost:5173", "http://localhost:5174"})
@RestController
@RequestMapping("/api")
public class CourseController {

    private static final List<Course> courseDatabase = new CopyOnWriteArrayList<>();
    private static final AtomicLong idGenerator = new AtomicLong(3);

    // in-memory "database" of enrollments
    private static final List<EnrollmentRequest> enrollmentDatabase = new CopyOnWriteArrayList<>();

    static {
        courseDatabase.add(new Course(1L, "CSIS3275", "Software Engineering"));
        courseDatabase.add(new Course(2L, "CSIS2200", "Database Systems"));
        courseDatabase.add(new Course(3L, "CSIS1100", "Introduction to Programming"));
    }

    @GetMapping("/courses")
    public ResponseEntity<List<Course>> getAllCourses() {
        if (courseDatabase.isEmpty()) {
            return ResponseEntity.noContent().build();
        }
        return ResponseEntity.ok(courseDatabase);
    }

    @PostMapping("/courses")
    public ResponseEntity<Course> addCourse(@RequestBody Course newCourse) {
        if (newCourse.getCode() == null || newCourse.getCode().isBlank()
                || newCourse.getTitle() == null || newCourse.getTitle().isBlank()) {
            return ResponseEntity.badRequest().build();
        }
        newCourse.setId(idGenerator.incrementAndGet());
        newCourse.setCode(newCourse.getCode().trim());
        newCourse.setTitle(newCourse.getTitle().trim());
        courseDatabase.add(newCourse);
        return ResponseEntity.status(HttpStatus.CREATED).body(newCourse);
    }

    // ---------- Enrollment ----------

    @PostMapping("/enrollments")
    public ResponseEntity<?> enrollCourse(@RequestBody EnrollmentRequest request) {
        // 1. studentId and courseId must be provided
        if (request.getStudentId() == null || request.getStudentId().isBlank()
                || request.getCourseId() == null) {
            return ResponseEntity.badRequest()
                    .body(Map.of("message", "Student ID and Course ID are required."));
        }

        // 2. the course must exist
        if (findCourse(request.getCourseId()) == null) {
            return ResponseEntity.status(HttpStatus.NOT_FOUND)
                    .body(Map.of("message", "Course not found."));
        }

        synchronized (enrollmentDatabase) {
            // 3. no duplicate enrollment
            for (EnrollmentRequest e : enrollmentDatabase) {
                if (e.getStudentId().equals(request.getStudentId())
                        && e.getCourseId().equals(request.getCourseId())) {
                    return ResponseEntity.status(HttpStatus.CONFLICT)
                            .body(Map.of("message", "Already enrolled in this course."));
                }
            }
            // 4. store it in memory
            enrollmentDatabase.add(request);
        }

        return ResponseEntity.status(HttpStatus.CREATED).body(request);
    }

    @GetMapping("/enrollments")
    public ResponseEntity<?> getEnrolledCourses(@RequestParam("studentId") String studentId) {
        List<Map<String, Object>> result = new ArrayList<>();

        for (EnrollmentRequest e : enrollmentDatabase) {
            if (e.getStudentId().equals(studentId)) {
                Map<String, Object> item = new LinkedHashMap<>();
                item.put("studentId", e.getStudentId());
                item.put("courseId", e.getCourseId());

                Course course = findCourse(e.getCourseId());
                if (course != null) {
                    item.put("courseCode", course.getCode());
                    item.put("courseTitle", course.getCode() + " - " + course.getTitle());
                }
                result.add(item);
            }
        }
        return ResponseEntity.ok(result);
    }

    private Course findCourse(Long id) {
        for (Course c : courseDatabase) {
            if (id.equals(c.getId())) {
                return c;
            }
        }
        return null;
    }
}



import { createRouter, createWebHistory } from 'vue-router'
import StudentLogin from '../components/StudentLogin.vue'
import HelloWorld from '../views/HelloWorld.vue'
import FacultyView from '../views/FacultyView.vue'
import EnrollmentView from '../views/EnrollmentView.vue'

const routes = [
  { path: '/', name: 'Login', component: StudentLogin },
  { path: '/helloworld', name: 'HelloWorld', component: HelloWorld },
  { path: '/faculty', name: 'Faculty', component: FacultyView },
  { path: '/enrollment', name: 'Enrollment', component: EnrollmentView }
]

const router = createRouter({
  history: createWebHistory(),
  routes
})

export default router




<template>
  <div class="container">
    <div class="header">
      <h1>Student Course Enrollment</h1>
      <div>
        <button @click="goBack" class="btn-secondary">Back to Courses</button>
        <button @click="logout" class="btn-secondary">Logout</button>
      </div>
    </div>

    <p class="student-info">Logged in Student ID: <strong>{{ studentId || 'Guest' }}</strong></p>

    <!-- Enroll Course Form -->
    <div class="card">
      <h3>Enroll in a Course</h3>
      <form @submit.prevent="enrollCourse" class="enroll-form">
        <select v-model="selectedCourseId" required>
          <option disabled value="">-- Select a Course --</option>
          <option v-for="course in availableCourses" :key="course.id" :value="course.id">
            {{ course.code }} - {{ course.title }}
          </option>
        </select>
        <button type="submit" class="btn-primary">Enroll</button>
      </form>
      <p v-if="message" class="status-msg">{{ message }}</p>
    </div>

    <!-- Enrolled Courses List -->
    <h2>My Enrolled Courses</h2>
    <table v-if="enrolledCourses.length > 0" class="course-table">
      <thead>
        <tr>
          <th>Enrollment / Course ID</th>
          <th>Student ID</th>
          <th>Course Info</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(item, index) in enrolledCourses" :key="index">
          <td>{{ item.courseId ?? item.id }}</td>
          <td>{{ item.studentId ?? studentId }}</td>
          <td>{{ item.courseTitle ?? item.title ?? ('Course ID: ' + (item.courseId ?? item.id)) }}</td>
        </tr>
      </tbody>
    </table>
    <p v-else>No enrolled courses yet.</p>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const studentId = ref(localStorage.getItem('userId') || '')
const availableCourses = ref([])
const enrolledCourses = ref([])
const selectedCourseId = ref('')
const message = ref('')

const fetchAvailableCourses = async () => {
  try {
    const res = await fetch('http://localhost:8080/api/courses')
    if (res.ok && res.status !== 204) {
      availableCourses.value = await res.json()
    }
  } catch (err) {
    console.error('Failed to load available courses:', err)
  }
}

const fetchEnrolledCourses = async () => {
  if (!studentId.value) return
  try {
    const res = await fetch(`http://localhost:8080/api/enrollments?studentId=${encodeURIComponent(studentId.value)}`)
    if (res.ok && res.status !== 204) {
      enrolledCourses.value = await res.json()
    }
  } catch (err) {
    console.error('Failed to load enrolled courses:', err)
  }
}

const enrollCourse = async () => {
  message.value = ''
  if (!studentId.value) {
    message.value = 'Missing studentId in localStorage. Please log in again.'
    return
  }
  try {
    const res = await fetch('http://localhost:8080/api/enrollments', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        studentId: studentId.value,
        courseId: selectedCourseId.value
      })
    })
    if (res.ok) {
      message.value = 'Enrollment successful!'
      selectedCourseId.value = ''
      await fetchEnrolledCourses()
    } else {
      message.value = 'Failed to enroll in course.'
    }
  } catch (err) {
    message.value = 'Network error. Check backend connection.'
  }
}

const goBack = () => {
  router.push('/helloworld')
}

const logout = () => {
  localStorage.clear()
  router.push('/')
}

onMounted(async () => {
  await fetchAvailableCourses()
  await fetchEnrolledCourses()
})
</script>

<style scoped>
.container { max-width: 800px; margin: 20px auto; font-family: sans-serif; }
.header { display: flex; justify-content: space-between; align-items: center; }
.student-info { color: #555; margin-top: 8px; }
.card { background: #f9f9f9; padding: 15px; border-radius: 8px; margin: 20px 0; border: 1px solid #ddd; }
.enroll-form { display: flex; gap: 10px; }
.enroll-form select { padding: 8px; flex: 1; border: 1px solid #ccc; border-radius: 4px; }
.btn-primary { padding: 8px 16px; background: #42b883; color: white; border: none; border-radius: 4px; cursor: pointer; }
.btn-secondary { padding: 8px 16px; background: #666; color: white; border: none; border-radius: 4px; cursor: pointer; margin-left: 8px; }
.status-msg { color: #2c7a7b; font-weight: bold; margin-top: 10px; }
.course-table { width: 100%; border-collapse: collapse; margin-top: 10px; }
.course-table th, .course-table td { border: 1px solid #ddd; padding: 10px; text-align: left; }
.course-table th { background-color: #f2f2f2; }
</style>