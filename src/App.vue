
<script setup>
import { ref } from 'vue'

// Student list
const students = ref([])

// Student form fields
const studentName = ref('')
const studentEmail = ref('')
const studentCourse = ref('')

// Store the ID of the student being edited
const editingId = ref(null)

// Generate student IDs
let nextId = 1

// CREATE and UPDATE operation
function saveStudent() {

  // Check whether the form is empty
  if (
    !studentName.value.trim() ||
    !studentEmail.value.trim() ||
    !studentCourse.value.trim()
  ) {
    alert('Please fill in all fields!')
    return
  }

  if (editingId.value !== null) {

    // UPDATE existing student
    const index = students.value.findIndex(
      student => student.id === editingId.value
    )

    students.value[index] = {
      id: editingId.value,
      name: studentName.value,
      email: studentEmail.value,
      course: studentCourse.value
    }

    alert('Student updated successfully!')

  } else {

    // CREATE new student
    students.value.push({
      id: nextId++,
      name: studentName.value,
      email: studentEmail.value,
      course: studentCourse.value
    })

    alert('Student added successfully!')
  }

  // Clear form after saving
  clearForm()
}

// READ operation
// Students are displayed using v-for in the template.

// EDIT operation
function editStudent(student) {

  studentName.value = student.name
  studentEmail.value = student.email
  studentCourse.value = student.course

  editingId.value = student.id
}

// DELETE operation
function deleteStudent(id) {

  const confirmDelete = confirm(
    'Are you sure you want to delete this student?'
  )

  if (confirmDelete) {

    students.value = students.value.filter(
      student => student.id !== id
    )

    alert('Student deleted successfully!')

    if (editingId.value === id) {
      clearForm()
    }
  }
}

// Clear form fields
function clearForm() {

  studentName.value = ''
  studentEmail.value = ''
  studentCourse.value = ''

  editingId.value = null
}
</script>

<template>
  <div class="container mt-5">

    <h2 class="text-center mb-4">
      Student Management System !
    </h2>

    <!-- Student Form -->
    <div class="card p-4 shadow-sm mb-4">

      <h4 class="mb-3">
        {{ editingId !== null ? 'Edit Student' : 'Add New Student' }}
      </h4>

      <form @submit.prevent="saveStudent">

        <!-- Student Name -->
        <div class="mb-3">
          <label class="form-label">Student Name</label>

          <input
            type="text"
            class="form-control"
            v-model="studentName"
            placeholder="Enter student name"
          />
        </div>

        <!-- Email -->
        <div class="mb-3">
          <label class="form-label">Email Address</label>

          <input
            type="email"
            class="form-control"
            v-model="studentEmail"
            placeholder="Enter email address"
          />
        </div>

        <!-- Course -->
        <div class="mb-3">
          <label class="form-label">Course</label>

          <select
            class="form-select"
            v-model="studentCourse"
          >
            <option value="">Select Course</option>
            <option value="Computer Engineering">
              Computer Engineering
            </option>
            <option value="Information Technology">
              Information Technology
            </option>
            <option value="Mechanical Engineering">
              Mechanical Engineering
            </option>
            <option value="Civil Engineering">
              Civil Engineering
            </option>
          </select>
        </div>

        <!-- Buttons -->
        <button type="submit" class="btn btn-primary me-2">
          {{ editingId !== null ? 'Update Student' : 'Add Student' }}
        </button>

        <button
          type="button"
          class="btn btn-secondary"
          @click="clearForm"
        >
          Cancel
        </button>

      </form>
    </div>

    <!-- Student List -->
    <div class="card p-4 shadow-sm">

      <h4 class="mb-3">Student List</h4>

      <p>
        Total Students: <strong>{{ students.length }}</strong>
      </p>

      <div class="table-responsive">

        <table class="table table-bordered table-striped">

          <thead class="table-dark">
            <tr>
              <th>Student ID</th>
              <th>Name</th>
              <th>Email</th>
              <th>Course</th>
              <th>Actions</th>
            </tr>
          </thead>

          <tbody>

            <!-- Display students -->
            <tr
              v-for="student in students"
              :key="student.id"
            >

              <td>{{ student.id }}</td>
              <td>{{ student.name }}</td>
              <td>{{ student.email }}</td>
              <td>{{ student.course }}</td>

              <td>

                <button
                  class="btn btn-warning btn-sm me-2"
                  @click="editStudent(student)"
                >
                  Edit
                </button>

                <button
                  class="btn btn-danger btn-sm"
                  @click="deleteStudent(student.id)"
                >
                  Delete
                </button>

              </td>

            </tr>

            <!-- Display message when no students exist -->
            <tr v-if="students.length === 0">
              <td colspan="5" class="text-center">
                No students found. Please add a student.
              </td>
            </tr>

          </tbody>

        </table>

      </div>
    </div>

  </div>
</template>
