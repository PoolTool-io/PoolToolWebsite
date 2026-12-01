<template>
  <!-- Public page that explains how to delete a PoolTool account. Google Play links to it
       from the store listing, so it must work without signing in. -->
  <v-card class="mx-auto" max-width="760" flat>
    <v-card-title class="text-h5">{{ $t("app.deleteAccountPageTitle") }}</v-card-title>
    <v-card-text class="text-body-1">
      <p>{{ $t("app.deleteAccountIntro") }}</p>

      <h3 class="text-h6 mt-4 mb-2">{{ $t("app.deleteAccountPageHow") }}</h3>
      <ol>
        <li>{{ $t("app.deleteAccountPageStepWeb") }}</li>
        <li>{{ $t("app.deleteAccountPageStepApp") }}</li>
      </ol>

      <h3 class="text-h6 mt-4 mb-2">{{ $t("app.deleteAccountPageWhat") }}</h3>
      <p>{{ $t("app.deleteAccountDeleted") }}</p>

      <h3 class="text-h6 mt-4 mb-2">{{ $t("app.deleteAccountPageKeptTitle") }}</h3>
      <p>{{ $t("app.deleteAccountKept") }}</p>

      <p class="mt-4">{{ $t("app.deleteAccountPageHelp") }}</p>
    </v-card-text>
    <v-card-actions>
      <v-btn v-if="isSignedIn" color="error" @click="$emit('deleteAccount')">
        {{ $t("app.deleteAccountPageButton") }}
      </v-btn>
      <v-btn v-else color="primary secondary--text" @click="$emit('signIn')">
        {{ $t("app.deleteAccountPageSignIn") }}
      </v-btn>
    </v-card-actions>
  </v-card>
</template>

<script>
export default {
  name: "DeleteAccountPage",
  computed: {
    isSignedIn() {
      return this.$store.getters.getIsSignedIn;
    },
  },
  mounted() {
    this.$emit("isLoaded", true);
  },
};
</script>
