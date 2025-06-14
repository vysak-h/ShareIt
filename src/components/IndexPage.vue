<script setup>
import {ref} from 'vue'

const theKey = ref('The Key will be here')
</script>

<template>
  <main>
    <div class="inputContent container-fluid">
      <div class="formContent">
        <div class="row d-flex">
          <div class="col-12 d-flex align-items-center justify-content-center p-2">
              <p>{{ theKey }}</p>
          </div>
          <div class="col-12 d-flex align-items-center justify-content-center p-2">
            <button type="button" class="GenerateButton btn btn-primary">Generate Key</button>
          </div>
          <div class="col-12 d-flex justify-content-center p-3 ">
            <div class="col-6">
              <!-- <label for="checkKeyText" class="form-label">Connect to another</label> -->
              <input
                type="text"
                class="form-control KeyInput"
                id="checkKeyText"
                placeholder="Type the key here"
              />
            </div>
          </div>
          <div class="col-12 d-flex align-items-center justify-content-center p-2">
            <button type="button" class="GenerateButton btn btn-primary">Connect</button>
          </div>
        </div>
      </div>
    </div>
  </main>
</template>

<style scoped>
@import '../assets/indexPage.css'
</style>