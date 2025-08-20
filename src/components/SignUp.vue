<template>
    <div>
        <form>
            <label>Email</label>
            <input type="email" required v-model="email">

            <label>Password</label>
            <input type="password" required v-model="password">

            <label>Role</label>
            <select v-model="role">
                
                <option value="Full stack">Full stack</option>
                <option value="Front end">Front end</option>
                <option value="Back end">Back end</option>
                <option value="Web designer">Web designer</option>                
            </select>

            <label>Skill</label>
            <input type="text" required v-model="tempskills" @keyup="addskills">
            <div v-for="skill in skills" @click="remove(skill)" :key="skill" class="out">
                {{ skill }}
            </div>
            <div>
                <input type="checkbox" required v-model="terms">
                <label>Accept terms and condition</label>
            </div>
        </form>
        <p>Email: {{ email }}</p>
        <p>Password: {{ password }}</p>
        <p>Role: {{ role }}</p>
        <p>Terms: {{ terms }}</p>
        <p>Skills: {{ skills }}</p>
    </div>
</template>

<script>
export default {
    data() {
        return {
            email: '',
            password: '',
            role: 'Full stack',
            terms: false,
            tempskills: '',
            skills: []
        }
    },
    methods: {
        addskills(e) {
            if (e.key === 'Enter' && this.tempskills.trim()) {
                e.preventDefault();
                if (!this.skills.includes(this.tempskills.trim())) {
                    this.skills.push(this.tempskills.trim());
                }
                this.tempskills = '';
            }
        },
        remove(skill) {
            this.skills = this.skills.filter(s => s !== skill);
        }
    }

}
</script>

<style>
form {
    max-width: 420px;
    margin: 30px auto;
    background: white;
    text-align: left;
    padding: 40px;
    border-radius: 10px;
}

label {
    display: inline-block;
    margin: 25px 0 15px;
    font-size: 0.6em;
    text-transform: uppercase;
    letter-spacing: 1px;
    font-weight: bold;
}

input,
select {
    display: block;
    padding: 10px 6px;
    width: 100%;
    box-sizing: border-box;
    border: none;
    border-bottom: 1px solid #ddd;
}

input[type="checkbox"] {
    display: inline-block;
    width: 16px;
    margin: 0 10px 0 0;
    position: relative;
    top: 2px;
}
.out{
    display: inline-block;
    margin-right: 10px;
    margin-top: 10px;
    border-radius: 10px;
    padding: 10px;
    font-size: 14px;
    letter-spacing: 1px;
    color: #777;
    cursor: pointer;
    font-weight: bold;
    background: #eee;
}
</style>
