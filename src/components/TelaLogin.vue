<script lang="ts">
import { defineComponent } from 'vue';

export default defineComponent({
    name: 'TelaLogin',
})
</script>

<template>

    <v-container class="fill-height d-flex justify-center align-center">
        <v-row>
            <v-col cols="12" class="d-flex justify-center">
                <v-card rounded="lg" elevation="6" width="100%" max-width="420" variant="elevated"
                    class="pa-6 d-flex flex-column justify-center align-center gap-4">
                       <h1>Login</h1>
                       <v-form class="w-100">
                        <v-text-field label="digite seu email" type="email"></v-text-field>
                         <v-text-field label="digite sua senha" type="senha"></v-text-field>
                       </v-form>
                       <v-btn variant="text" class="text-primary"> Esqueci minha senha</v-btn>
                       <v-btn varinat="text" class="text-primary">criar conta</v-btn>



                </v-card>
            </v-col>
        </v-row>
    </v-container>


</template>