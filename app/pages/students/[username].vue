<template>
    <div v-if="student">
        <h2>Details of {{ username }}</h2>
        {{ student }}
    </div>

    <div v-if="subjects">
        <h2>Enrolled in:</h2>
        <table>
            <thead>
                <tr>
                    <th>Code</th>
                    <th>Course Year</th>
                    <th>Name</th>
                    <th>School Year</th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="subject in subjects" :key="subject.code">
                    <td>{{ subject.code }}</td>
                    <td>{{ subject.courseYear }}</td>
                    <td>{{ subject.name }}</td>
                    <td>{{ subject.schoolYear }}</td>
                </tr>
            </tbody>
        </table>
    </div>

    <h2>Error messages:</h2>
    {{ messages }}
</template>

<script setup>
const route = useRoute()
const username = route.params.username

const config = useRuntimeConfig()
const api = config.public.apiBase
const {data: student, error: studentErr} = await useFetch(`${api}/students/${username}`)

const messages = ref({})

if(studentErr.value) messages.value.push(studentErr.value)
</script>