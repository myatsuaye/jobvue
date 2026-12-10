<template>
    <v-container fluid>
        <h1 class="text-center bg-cyan-accent-4">Job Application Portal</h1>

        <v-row>
            <v-col cols="7">
                <v-table gridlines="all" >
                    <thead class="bg-cyan-darken-1">
                        <tr>
                            <th class="text-center">Title</th>
                            <th class="text-center">Department</th>
                            <th class="text-center">Location</th>
                            <th class="text-center">Salary</th>
                            <th class="text-center">Action</th>
                        </tr>
                    </thead>

                    <tbody class="bg-cyan-lighten-4">
                        <tr v-for="(item,index) in jobs" :key="index">
                            <td>{{ item.title }}</td>
                            <td>{{ item.department }}</td>
                            <td>{{ item.location }}</td>
                            <td>{{ item.salary }}</td>
                             <td>
                                
                                <v-btn variant="outlined" class="bg-teal-darken-3 " @click="editJob(index,item)">Edit</v-btn>
                                <v-btn variant="outlined" class="ml-2 bg-red-darken-3" @click="deleteJob(index)" > Delete</v-btn>
                    
                            </td>
                        </tr>
                    </tbody>
                </v-table>
            </v-col>
            <v-card >
            <v-col cols="5">
                <v-row no-gutters>
                     <v-col cols="12">
                        <v-text-field label="Job Title" variant="outlined" v-model="job.title"></v-text-field>
                    </v-col>

                    <v-col cols="12">
                        <v-text-field label="Department" variant="outlined"  v-model="job.department"></v-text-field>
                    </v-col>

                    <v-col cols="12">
                        <v-text-field label="Location" variant="outlined"  v-model="job.location"></v-text-field>
                    </v-col>

                    <v-col cols="12">
                        <v-text-field label="Salary" variant="outlined" v-model="job.salary" ></v-text-field>
                    </v-col>

                    <v-col class="text-right">
                        <v-btn variant="outlined" @click="saveJob()" class="bg-lime-darken-4" >
                            {{ saveorUpdate }}
                        </v-btn>
                    </v-col>

                </v-row>

            </v-col>
            </v-card>

        </v-row>

    </v-container>

    <RouterView/>
</template>

<script>
export default {
    data: () => ({
        jobs: [
            {
                title: "Web Developer",
                department: "IT",
                location: "New York",
                salary: "$80,000"
            },
            {
                title: "Graphic Designer",
                department: "Marketing",
                location: "San Francisco",
                salary: "$70,000"
            },
            {
                title: "Project Manager",
                department:"Operation",
                location:"Los Angeles",
                salary:"$90000",
            
            },
             {
            title: "HR Specialist",
            department: "Human Resources",
            location: "Chicago",
            salary: "$60,000"
        }


        ],

        job: {
            title: "",
            department: "",
            location: "",
            salary: ""
        },

        editIndex: -1,
        saveorUpdate: "Save"

    }),

    props: {},

    mounted: function() {
        this.getJobs();
    },

    methods: {

        saveJob() {

            if (this.saveorUpdate == "Save") {

                this.jobs.push({...this.job});

            } else {

                this.updateJob();

                console.log("update");

            }

            this.storeJob();

        },

        storeJob() {
                    localStorage.setItem( "jobs",JSON.stringify(this.jobs));
                     this.job = {
                        title: "",
                        department: "",
                        location: "",
                        salary: ""
            };

        },

        getJobs() {

            let items = JSON.parse(
                localStorage.getItem("jobs")
            );

            if (items == null) {

                localStorage.setItem("jobs",JSON.stringify(this.jobs) );

            } else {

                this.jobs.splice(0, this.jobs.length);

                this.jobs.push(...items);

            }

        },

        editJob(index, item) {

            console.log(index);

            this.editIndex = index;

            this.job = {...item};

            this.saveorUpdate = "Update";

        },

        updateJob() {

            console.log(this.job);

            if (this.editIndex != -1) {

                this.jobs[this.editIndex] = {...this.job};

            }

            this.saveorUpdate = "Save";

            this.editIndex = -1;

        },

        deleteJob(index) {

            console.log(index);

            if (confirm("Are you sure you want to delete?")) {

                this.jobs.splice(index, 1);

                this.storeJob();

            }

            this.saveorUpdate = "Save";

        

        }

    },

    watch: {},

    components: {}

};
</script>

<style scoped>

</style>