<template>
    <v-container fluid>
    
    <v-row>
        <v-col cols="6">
  <v-table>
    <thead>
      <tr>
        <th class="text-left">
          Name
        </th>
        <th class="text-left">
          Age
        </th>
        <th class="text-left">
          Address
        </th>
        <th class="text-left">
          Action
        </th>
      </tr>
    </thead>
    <tbody>
      <tr
        v-for="(item,index) in students"
        :key="index"
      >
        <td>{{ item.name }}</td>
        <td>{{ item.age }}</td>
        <td>{{ item.address }}</td>
        <td><v-btn variant="outlined" @click="editStudent(index, item)">Edit</v-btn>
        <v-btn variant="outlined" @click="deleteStudent(index)" class="ml-2">Delete</v-btn></td>
      </tr>
    </tbody>
  </v-table>
</v-col>
<v-col cols="6">
                <v-row no-gutters>
                    <v-col cols="12">
                        <v-text-field label="Name" variant="outlined" v-model="student.name"></v-text-field>
                    </v-col>
                    <v-col cols="12">
                        <v-text-field label="Age" variant="outlined"v-model="student.age"></v-text-field>
                    </v-col>
                    <v-col cols="12">
                        <v-text-field label="Address" variant="outlined" v-model="student.address"></v-text-field>
                    </v-col>
                    <v-col class="text-right">
                        <v-btn variant="outlined" @click="saveStudent()">{{ saveorUpdate }}</v-btn>
                    </v-col>
                    
                </v-row>          
            </v-col>
        
    </v-row>
    </v-container>
  <RouterView/>
</template>
<script>
export default {
  data: () => ({
    students:[
        {
            name:"Aye Aye",
            age:20,
            address:"mdy"
        },
        {
            name:"Su Su ",
            age:23,
            address:"Ygn"
        }
    ],
    student:
        {
            name:" ",
            age:0,
            address:"",
        },
        editIndex: -1,
        saveorUpdate:"Save"
  
  }),
   props: {},
  mounted: function() {
    this.getStudents();
  },
  methods: { 
    saveStudent(){
      // console.log(this.student);
      if(this.saveorUpdate == "Save"){
        this.students.push(this.student);
      }else{
        this.updateStudent();
        console.log("update");
        
      }
        
        this.storeStudent();

    },
    storeStudent(){
        localStorage.setItem("students",JSON.stringify(this.students));
         this.student = {
            name:" ",
            age:0,
            address:"",
        };
    },
    getStudents(){
        let items = JSON.parse(localStorage.getItem("students"));
        this.students.splice(0,this.students.length);
        this.students.push(...items);
        console.log(items);
    },
    editStudent(index, item){
        console.log(index);
        this.editIndex = index;
        this.student = {...item};
        this.saveorUpdate ="Update";
    },
    updateStudent(){
              console.log(this.student);

        if(this.editIndex != -1){
            this.students[this.editIndex ] = {...this.student};
        }
        this.saveorUpdate = "Save";
        

    },
    deleteStudent(index){
      console.log(index);
      this.students.splice(index,1);
      this.storeStudent();
      this.getStudents();
      

    }
},
  watch: {},
  components: {}
};
</script>
<style scoped>

</style>