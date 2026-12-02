<template>
  <v-container class="py-8 delete-account-page" style="max-width: 720px">
    <h1 class="text-h4 mb-4">Delete your PoolTool account</h1>

    <p>
      PoolTool accounts let you verify stake addresses, claim pool operator
      access, save favourites, and sync settings. You can delete your account
      from the PoolTool mobile apps or from this page when you are signed in.
    </p>

    <h2 class="text-h6 mt-6 mb-2">In the mobile app</h2>
    <ol>
      <li>Open the app and sign in.</li>
      <li>Go to account settings.</li>
      <li>Choose <strong>Delete account</strong> and confirm with your password.</li>
    </ol>

    <h2 class="text-h6 mt-6 mb-2">What we remove</h2>
    <ul>
      <li>Sign-in tokens and password</li>
      <li>Verified stake addresses and pool claims</li>
      <li>Settings, favourites, and API keys linked to your account</li>
      <li>Pending verification and password-reset requests for your addresses</li>
    </ul>

    <h2 class="text-h6 mt-6 mb-2">What we keep</h2>
    <ul>
      <li>
        On-chain payment records used for address verification (<code>auth_watch</code>)
        — they are not tied to a user profile.
      </li>
      <li>
        Push notification subscriptions on a device until you remove them in the
        app (they belong to the device token, not your account).
      </li>
    </ul>

    <p class="mt-4">
      After deletion you can register again with the same stake address if you wish.
    </p>

    <v-divider class="my-8" />

    <h2 class="text-h6 mb-3">Delete here (signed in)</h2>

    <v-alert v-if="!isSignedIn" type="info" outlined dense>
      Sign in with the account button in the menu, then return to this page to
      delete your account.
    </v-alert>

    <v-form v-else @submit.prevent="onSubmit">
      <p class="mb-2">
        Signed in as user <code>{{ userId }}</code>. Enter your password to
        confirm permanent deletion.
      </p>
      <v-text-field
        v-model="password"
        :type="showPassword ? 'text' : 'password'"
        label="Password"
        autocomplete="current-password"
        :append-icon="showPassword ? 'mdi-eye' : 'mdi-eye-off'"
        @click:append="showPassword = !showPassword"
        outlined
        dense
        class="mb-2"
      />
      <v-checkbox
        v-model="confirmed"
        hide-details
        class="mt-0 mb-4"
        label="I understand this cannot be undone."
      />
      <v-alert v-if="error" type="error" dense outlined class="mb-3">
        {{ error }}
      </v-alert>
      <v-alert v-if="success" type="success" dense outlined class="mb-3">
        Your account has been deleted. You have been signed out.
      </v-alert>
      <v-btn
        color="error"
        :disabled="!canSubmit"
        :loading="loading"
        type="submit"
      >
        Delete my account
      </v-btn>
    </v-form>

    <p class="mt-8 text--secondary">
      Questions? Contact
      <a href="mailto:admin@pooltool.io">admin@pooltool.io</a>.
    </p>
  </v-container>
</template>

<script>
import { deleteUserAccount } from "@/services/api";

export default {
  name: "delete-account-page",
  data() {
    return {
      password: "",
      showPassword: false,
      confirmed: false,
      loading: false,
      error: null,
      success: false,
    };
  },
  computed: {
    userId() {
      return this.$store.getters.getUserId;
    },
    isSignedIn() {
      return this.$store.getters.getIsSignedIn && this.userId;
    },
    canSubmit() {
      return (
        this.password &&
        this.confirmed &&
        !this.loading &&
        !this.success
      );
    },
  },
  mounted() {
    this.$emit("isLoaded", true);
  },
  methods: {
    signOutLocal() {
      localStorage.removeItem("pt_user_id");
      localStorage.removeItem("pt_token");
      this.$store.commit("setUserId", null);
      this.$store.commit("setIsSignedIn", false);
      this.$store.dispatch("unbindUserData");
    },
    onSubmit() {
      if (!this.canSubmit) return;
      this.loading = true;
      this.error = null;
      deleteUserAccount(this.userId, this.password)
        .then(() => {
          this.success = true;
          this.password = "";
          this.signOutLocal();
        })
        .catch((err) => {
          const status = err.response && err.response.status;
          if (status === 401) {
            this.error = "Incorrect password.";
          } else if (status === 403) {
            this.error =
              "This account cannot be deleted here (for example, an administrator account).";
          } else {
            this.error = "Could not delete account. Please try again later.";
          }
        })
        .finally(() => {
          this.loading = false;
        });
    },
  },
};
</script>