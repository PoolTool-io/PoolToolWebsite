<template>
  <div>
    <v-alert v-if="this.pool == null" color="error">Pool Not Found</v-alert>
    <genesis-bar
      v-if="!ismobile"
      :showBlockIcons="showBlockIcons"
      :ispulseVisible="ispulseVisible"
      currency="ada"
      :mini="true"
      :genesis="genesis"
      :nightmode="nightmode"
    ></genesis-bar>
    <div v-if="this.pool != null">
      <v-breadcrumbs
        class="pl-0 pt-0 pb-0"
        :dark="nightmode"
        :items="breadcrumbs"
        ><template v-slot:divider>
          <v-icon>mdi-forward</v-icon>
        </template></v-breadcrumbs
      >

      <pool-widget
        :poolstats="poolstats"
        :reward_address="reward_address"
        :owners="owners"
        class="pb-1"
        :pool="pool"
        :nightmode="nightmode"
        :currentGenesis="genesis"
        thisheight="0"
      ></pool-widget>
      <v-tabs dark show-arrows class="mb-0">
        <v-tab :to="'/pool/' + this.$route.params.poolid + '/epochs'">{{
          $t("global.epoch")
        }}</v-tab>
        <v-tab :to="'/pool/' + this.$route.params.poolid + '/blocks'">{{
          $t("global.blocks")
        }}</v-tab>
        <v-tab :to="'/pool/' + this.$route.params.poolid + '/orphans'">{{
          $t("global.orphans")
        }}</v-tab>
        <v-tab :to="'/pool/' + this.$route.params.poolid + '/metrics'">{{
          $t("app.poolPage.metrics")
        }}</v-tab>
        <v-tab :to="'/pool/' + this.$route.params.poolid + '/curve'">{{
          $t("app.poolPage.curves")
        }}</v-tab>
        <v-tab
          v-if="isSignedIn && (poolIsMine || !pool.claimed)"
          :to="'/pool/' + this.$route.params.poolid + '/manage'"
          >{{ $t("app.poolPage.manage") }}</v-tab
        >
        <v-tab
          v-if="!pool.genesis && network == 'Mainnet'"
          :to="'/pool/' + this.$route.params.poolid + '/awards'"
          >{{ $t("app.poolPage.awards") }}</v-tab
        >
        <v-tab
          v-if="isAdmin"
          :to="'/pool/' + this.$route.params.poolid + '/admin'"
          >{{ $t("app.poolPage.admin") }}</v-tab
        >
      </v-tabs>
      <router-view
        :owners="owners"
        :poolstats="poolstats"
        :userData="userData"
        :poolIsMine="poolIsMine"
        :pool="this.pool"
        :userId="userId"
        :nightmode="nightmode"
        :genesis="genesis"
      ></router-view>
    </div>
  </div>
</template>

<script>
import { getPool } from "@/services/api";
import { wsClient } from "@/services/ws";
import pooltable from "@/mixins/pooltable";
export default {
  props: [
    "nightmode",
    "userId",
    "ispulseVisible",
    "currency",
    "ismobile",
    "showBlockIcons",
  ],
  mixins: [pooltable],

  data() {
    return {
      genesisLoaded: true,
      pool_raw: {},
      owners_raw: {},
      poolstats: {
        firstEpoch: 0,
        metadataHash: "",
        description: "",
        metadataUrl: "",
        mdLastCheck: null,
        homePage: "",
        delegatorCount: "",
        public_note: "",
        pooltoolbot_subscribers: 0,
        reward_account: null,
        reward_address: null,
        pool_owners: null,
        owners: null,
        relay_details: null,
        extended_json: null,
        live_stake: 0,
      },
    };
  },
  updated() {
    this.$emit("isLoaded", true);
  },

  components: {
    PoolWidget: () => import("@/components/PoolWidget"),
    GenesisBar: () => import("@/components/GenesisBar"),
  },
  watch: {
    pool_id: {
      immediate: true,
      handler(new_pool_id) {
        this.$store.dispatch("bindSinglePool", new_pool_id);
      },
    },
    poolindex: {
      immediate: true,
      async handler() {
        if (
          this.poolindex != null &&
          typeof this.$route.params.poolid !== "undefined"
        ) {
          try {
            const { data } = await getPool(this.$route.params.poolid);
            if (data && data.pool_stats) {
              this.poolstats = { ...this.poolstats, ...data.pool_stats };
            }
          } catch (e) {
            console.error("Failed to fetch pool stats", e);
          }
        }
      },
    },
  },
  computed: {
    isAdmin: function () {
      return (
        this.userData != null &&
        typeof this.userData.authority != "undefined" &&
        this.userData.authority == "administrator"
      );
    },
    pool_id: function () {
      return this.$route.params.poolid;
    },
    pool: function () {
      var ls = this.$store.getters.getPools;
      if (this.poolindex != null) {
        var selected_pool = ls[this.poolindex];
        selected_pool["height"] = this.heights;
        selected_pool["blockstake"] =
          (this.activestake != null && this.activestake !== 0)
            ? this.activestake
            : (selected_pool.active_stake ?? selected_pool.live_stake ?? 0);

        selected_pool["roi"] = selected_pool.epoch_ros ?? 0;
        selected_pool["epoch_tax"] = selected_pool.epoch_tax ?? 0;
        selected_pool["epoch_rewards"] = selected_pool.epoch_rewards ?? 0;
        selected_pool["lifetimeroi"] = selected_pool.lifetime_ros ?? 0;
        selected_pool["lifetimeStake"] = selected_pool.lifetime_stake ?? 0;
        selected_pool["lifetimeTax"] = selected_pool.lifetime_tax ?? 0;
        selected_pool["lifetimeRewards"] = selected_pool.lifetime_rewards ?? 0;
        selected_pool["roifcp1"] = selected_pool.prev_epoch_ros ?? 0;
        selected_pool["fcp1EpochTax"] = 0;
        selected_pool["fcp1EpochRewards"] = 0;

        return selected_pool;
      }
      return {};
    },
    poolindex: function () {
      var ls = this.$store.getters.getPoolIndex;

      return this.$route.params.poolid in ls
        ? ls[this.$route.params.poolid]
        : null;
    },

    heights: function () {
      var ls = this.$store.getters.heights;
      return this.$route.params.poolid in ls
        ? ls[this.$route.params.poolid]
        : 0;
    },
    rewardstake: function () {
      var ls = this.$store.getters.rewardstake;
      if (this.genesis.epoch - 2 in ls) {
        return this.$route.params.poolid in ls[this.genesis.epoch - 2]
          ? ls[this.genesis.epoch - 2][this.$route.params.poolid]
          : 0;
      }
      return 0;
    },
    activestake: function () {
      var ls = this.$store.getters.activestake;
      return this.$route.params.poolid in ls
        ? ls[this.$route.params.poolid]
        : 0;
    },
    rewards: function () {
      var ls = this.$store.getters.rewards;
      return this.$route.params.poolid in ls
        ? ls[this.$route.params.poolid]
        : 0;
    },
    rewardsnp1: function () {
      var ls = this.$store.getters.activestake;
      return this.$route.params.poolid in ls
        ? ls[this.$route.params.poolid]
        : 0;
    },

    reward_address: function () {
      return this.poolstats.reward_account;
    },
    owners: function () {
      return this.poolstats.pool_owners != null ? this.poolstats.pool_owners : [];
    },
    refetch_watch: function () {
      return this.pool.pool_id;
    },
    network: function () {
      return this.$store.getters.getNetwork;
    },

    saturationpoint: function () {
      return this.genesis.total_utxo / 500;
    },

    genesis: function () {
      return this.$store.getters.getGenesis;
    },
    isInactive: function () {
      return this.$store.getters.getIsInactive;
    },
    isSignedIn: function () {
      return this.$store.getters.getIsSignedIn;
    },

    pooladdstripes: function () {
      return false;
    },

    breadcrumbs: function () {
      return [
        {
          text: "Home",
          disabled: false,
          to: "/",
        },
        {
          text: this.$options.filters.ellipsiscrypto(
            this.$route.params.poolid,
            16
          ),
          disabled: true,
          to: "/pools/" + this.$route.params.poolid,
        },
      ];
    },

    userData: function () {
      return this.$store.getters.getUserData;
    },
    poolIsMine: function () {
      if (
        this.userData != null &&
        typeof this.userData.myPools != "undefined"
      ) {
        return (
          Object.keys(this.userData.myPools).indexOf(
            this.$route.params.poolid
          ) > -1
        );
      } else {
        return false;
      }
    },
  },
  async created() {
    this._subscribePoolStats(this.$route.params.poolid);
  },
  beforeDestroy() {
    this._unsubscribePoolStats(this._subscribedPoolId);
  },
  methods: {
    _subscribePoolStats(poolId) {
      if (!poolId) return;
      this._subscribedPoolId = poolId;
      wsClient.subscribe("pool_stats", { pool_id: poolId }, (data) => {
        if (data && data.public_note !== undefined) {
          this.poolstats = { ...this.poolstats, ...{
            public_note: data.public_note,
            description: data.description ?? this.poolstats.description,
            homePage: data.homePage ?? this.poolstats.homePage,
            metadataHash: data.metadata_hash ?? this.poolstats.metadataHash,
            metadataUrl: data.metadata ?? this.poolstats.metadataUrl,
          }};
        }
      });
    },
    _unsubscribePoolStats(poolId) {
      if (poolId) wsClient.unsubscribe("pool_stats", { pool_id: poolId });
    },
  },
};
</script>
