<!--
  - Copyright 2019 SpinalCom - www.spinalcom.com
  -
  -  This file is part of SpinalCore.
  -
  -  Please read all of the following terms and conditions
  -  of the Free Software license Agreement ("Agreement")
  -  carefully.
  -
  -  This Agreement is a legally binding contract between
  -  the Licensee (as defined below) and SpinalCom that
  -  sets forth the terms and conditions that govern your
  -  use of the Program. By installing and/or using the
  -  Program, you agree to abide by all the terms and
  -  conditions stated or referenced herein.
  -
  -  If you do not agree to abide by these terms and
  -  conditions, do not demonstrate your acceptance and do
  -  not install or use the Program.
  -  You should have received a copy of the license along
  -  with this file. If not, see
  -  <http://resources.spinalcom.com/licenses.pdf>.
  -->

<template>
  <v-card dark class="plugin-spinal-linker">
    <v-toolbar dark dense class="plugin-spinal-linker-toolbar">
      <v-toolbar-title
        v-if="searchOpen === false"
        class="plugin-spinal-linker-title"
      >
        <div
          v-if="selectId !== contextId"
          class="plugin-spinal-linker-title-context"
        >
          {{ contextName }}
        </div>
        <div class="plugin-spinal-linker-title-node">
          {{ nodeName }}
        </div>
      </v-toolbar-title>
      <v-toolbar-title v-else class="plugin-spinal-linker-search">
        <v-text-field
          v-model="search"
          placeholder="Search or path: context/node/..."
          :loading="pathSearchLoading"
          autofocus
          dark
          flat
          solo
          background-color="#2b2b2b"
          prepend-inner-icon="search"
          hide-details
        ></v-text-field>
      </v-toolbar-title>
      <v-btn
        class="plugin-spinal-linker-search-btn"
        icon
        small
        @click="onToggleSearch"
      >
        <v-icon>{{ searchOpen ? 'close' : 'search' }}</v-icon>
      </v-btn>
    </v-toolbar>

    <v-layout px-2 py-1 class="plugin-spinal-linker-layout spinal-scrollbar">
      <!-- relation: name / type / in context, applied on change -->
      <div class="plugin-spinal-linker-relation-bar">
        <v-combobox
          class="plugin-spinal-linker-relation-name"
          v-model="proxyRelationName"
          :items="relationNameItems"
          :menu-props="menuProps"
          :search-input.sync="relationSearch"
          :loading="loadingUpdateRelations"
          attach
          placeholder="Relation name"
          single-line
          hide-details
          dark
          @change="onRelationNameChange"
        >
          <template v-slot:item="{ item }">
            <v-list-tile-content>
              <v-list-tile-title>{{ item }}</v-list-tile-title>
              <v-list-tile-sub-title>
                {{ (nodeRelations[item] || []).join(', ') }}
              </v-list-tile-sub-title>
            </v-list-tile-content>
          </template>
        </v-combobox>
        <v-select
          class="plugin-spinal-linker-relation-type"
          v-model="proxyRelationType"
          :items="relationTypeItems"
          :menu-props="menuProps"
          :disabled="relationTypeItems.length <= 1"
          v-tooltip="'Relation type'"
          attach
          single-line
          hide-details
          dark
          @change="onRelationTypeChange"
        ></v-select>
        <v-btn
          class="plugin-spinal-linker-row-btn plugin-spinal-linker-context-btn"
          icon
          small
          v-tooltip="
            inContextProxy
              ? 'Links are added in the context (click to turn off)'
              : 'Links are added outside the context (click to turn on)'
          "
          @click="onToggleInContext"
        >
          <v-icon small :color="inContextProxy ? 'amber' : 'grey'">
            {{ inContextProxy ? 'layers' : 'layers_clear' }}
          </v-icon>
        </v-btn>
      </div>

      <div v-if="pathSearchMessage" class="plugin-spinal-linker-path-msg">
        {{ pathSearchMessage }}
      </div>

      <v-treeview
        class="plugin-spinal-linker-treeview"
        :items="items"
        :load-children="loadChildren"
        :open.sync="open"
        :search="treeSearch"
        item-key="id"
        item-text="name"
        item-children="children"
        open-on-click
        transition
        :hoverable="true"
      >
        <template v-slot:label="{ item }">
          <span
            class="spinal-linker-label-name"
            :class="{
              'plugin-spinal-linker-path-match': highlightIds.includes(item.id),
            }"
            :data-linker-id="item.id"
            v-tooltip="item.name"
            >{{ item.name }}</span
          >
        </template>
        <template v-slot:append="{ item }">
          <div class="plugin-spinal-linker-row-actions">
            <v-btn
              class="plugin-spinal-linker-row-btn"
              icon
              small
              :href="getInspectorUrl(item.id)"
              target="_blank"
              @click.stop
              v-tooltip="'Open in Graph Inspector'"
            >
              <v-icon small color="white">workspaces_outline</v-icon>
            </v-btn>
            <v-btn
              v-if="item.linkedState === 1"
              class="plugin-spinal-linker-row-btn"
              icon
              small
              @click.stop="unlinkNode(item)"
              v-tooltip="'Unlink node'"
            >
              <v-icon small :color="getColor(item)">link_off</v-icon>
            </v-btn>
            <v-btn
              v-else-if="item.id !== selectId"
              class="plugin-spinal-linker-row-btn"
              icon
              small
              v-tooltip="'Link node'"
              @click.stop="linkNode(item)"
            >
              <v-icon small>link</v-icon>
            </v-btn>
          </div>
        </template>
      </v-treeview>
    </v-layout>
    <SpinalLinkerDialogShowItems
      :idsLinked="linkedIds.filter((id) => !linkedInContextIds.includes(id))"
      :idsIncontextLinked="linkedInContextIds"
      @unlink-nodes="unlinkNodes"
    ></SpinalLinkerDialogShowItems>
  </v-card>
</template>

<script>
import {
  SpinalGraphService,
  SPINAL_RELATION_TYPE,
  SPINAL_RELATION_LST_PTR_TYPE,
  SPINAL_RELATION_PTR_LST_TYPE,
} from 'spinal-env-viewer-graph-service';
import { FileSystem } from 'spinal-core-connectorjs';
import SpinalLinkerDialogShowItems from './SpinalLinkerDialogShowItems.vue';

const RELATION_TYPE_LIST = [
  SPINAL_RELATION_PTR_LST_TYPE,
  SPINAL_RELATION_LST_PTR_TYPE,
  SPINAL_RELATION_TYPE,
];

// The panel uses closeBehaviour "delete": the component is rebuilt on every
// open. Keep the tree state here so reopening does not collapse everything.
const treeCache = {
  items: [],
  open: [],
  search: '',
  searchOpen: false,
};
// last relation applied with the check button, reused on the next open
const relationCache = {
  name: null,
  type: null,
  inContext: false,
};

// info.id of the children of a relation. The synchronous getChildrenIds() answers on a hub not converted, and on a
// converted hub when the children are listed with their node (256 or less, --graph-list-max of the hub); past that
// it throws SpinalGraphDataError 'children-not-listed' and the ids are asked to the hub (nothing loaded).
async function relationChildrenIds(relation) {
  try {
    return relation.getChildrenIds();
  } catch (error) {
    if (!error || error.code !== 'children-not-listed') throw error;
  }
  return relation.getChildrenIdsAsync();
}

export default {
  name: 'SpinalLinker',
  components: { SpinalLinkerDialogShowItems },
  data: function () {
    return {
      selectId: 0,
      contextId: 0,
      relationName: '',
      proxyRelationName: '',
      relationSearch: null,
      relationType: SPINAL_RELATION_PTR_LST_TYPE,
      proxyRelationType: SPINAL_RELATION_PTR_LST_TYPE,
      defaultRelationType: SPINAL_RELATION_PTR_LST_TYPE,
      nodeRelations: {}, // { [relationName]: relationType[] }
      searchOpen: treeCache.searchOpen,
      inContextProxy: false,
      inContext: false,
      search: treeCache.search,
      items: treeCache.items,
      open: treeCache.open,
      linkedIds: [],
      linkedInContextIds: [],
      loadingUpdateRelations: false,
      highlightIds: [],
      pathSearchMessage: '',
      pathSearchLoading: false,
      pathSearchToken: 0,
      pathSearchTimer: null,
      menuProps: {
        dark: true,
        offsetY: true,
        maxHeight: 300,
        contentClass: 'plugin-spinal-linker-menu',
      },
    };
  },
  computed: {
    nodeName: function () {
      if (this.selectId)
        return (
          FileSystem._objects[this.selectId]?.info?.name?.get() || 'undefined'
        );
      return 'undefined';
    },
    contextName: function () {
      if (this.contextId)
        return (
          FileSystem._objects[this.contextId]?.info?.name?.get() || 'undefined'
        );
      return 'undefined';
    },
    isPathSearch() {
      return this.search ? this.search.includes('/') : false;
    },
    // a path search ("a/b/c") is resolved by searchPath, not by the treeview
    treeSearch() {
      return this.isPathSearch ? '' : this.search;
    },
    relationNameItems() {
      return Object.keys(this.nodeRelations).sort((a, b) =>
        a.localeCompare(b)
      );
    },
    // name typed in the combobox (not yet committed) or the selected one
    proxyRelationNameStr() {
      const val =
        typeof this.relationSearch === 'string'
          ? this.relationSearch
          : this.proxyRelationName;
      return typeof val === 'string' ? val.trim() : '';
    },
    // an existing relation keeps its type, a new one can use any type
    relationTypeItems() {
      const types = this.nodeRelations[this.proxyRelationNameStr];
      return types && types.length > 0 ? types : RELATION_TYPE_LIST;
    },
  },
  watch: {
    relationTypeItems(types) {
      if (!types.includes(this.proxyRelationType)) {
        this.proxyRelationType = types.includes(this.defaultRelationType)
          ? this.defaultRelationType
          : types[0];
      }
    },
    items(val) {
      treeCache.items = val;
    },
    open(val) {
      treeCache.open = val;
    },
    search(val) {
      treeCache.search = val;
      clearTimeout(this.pathSearchTimer);
      if (val && val.includes('/')) {
        this.pathSearchTimer = setTimeout(() => this.searchPath(val), 400);
      } else {
        this.pathSearchToken++;
        this.pathSearchLoading = false;
        this.highlightIds = [];
        this.pathSearchMessage = '';
      }
    },
    searchOpen(val) {
      treeCache.searchOpen = val;
    },
  },
  methods: {
    getColor(item) {
      if (this.linkedInContextIds.find((id) => id === item.id)) {
        return 'red';
      }
      return 'orange';
    },
    // case and accent insensitive: "piece" matches "Pièce"
    normalizeName(str) {
      return String(str || '')
        .normalize('NFD')
        .replace(/[\u0300-\u036f]/g, '')
        .toLowerCase()
        .trim();
    },
    // exact matches first, otherwise the names containing the segment
    findItemsByName(list, segment) {
      const seg = this.normalizeName(segment);
      const exact = list.filter((it) => this.normalizeName(it.name) === seg);
      if (exact.length > 0) return exact;
      return list.filter((it) => this.normalizeName(it.name).includes(seg));
    },
    async getItemChildren(item) {
      if (!item.children) return [];
      if (item.children.length === 0) await this.loadChildren(item);
      return item.children || [];
    },
    // "spatial/DEI/Etage 1/199-Pièce": walk the tree from the contexts,
    // loading and opening each level, then highlight the last segment
    async searchPath(path) {
      const token = ++this.pathSearchToken;
      const isStale = () => token !== this.pathSearchToken;
      const segments = path.split('/').map((seg) => seg.trim());
      while (segments.length > 0 && segments[0] === '') segments.shift();
      this.highlightIds = [];
      this.pathSearchMessage = '';
      if (segments.length === 0) return;

      this.pathSearchLoading = true;
      const toOpen = [];
      let parent = null;
      let found = [];
      try {
        let list = this.items;
        for (let i = 0; i < segments.length; i++) {
          const seg = segments[i];
          const isLast = i === segments.length - 1;
          if (seg === '') continue; // "a//b" or trailing "/"
          const matches = this.findItemsByName(list, seg);
          if (matches.length === 0) {
            this.pathSearchMessage = parent
              ? `"${seg}" not found in "${parent.name}"`
              : `"${seg}" not found`;
            break;
          }
          if (isLast) {
            found = matches;
            break;
          }
          parent = matches[0];
          toOpen.push(parent.id);
          list = await this.getItemChildren(parent);
          if (isStale()) return;
        }
      } catch (e) {
        console.error(e);
      }
      if (isStale()) return;
      // trailing "/" (or not found): show the deepest node reached
      if (found.length === 0 && parent) found = [parent];
      this.highlightIds = found.map((it) => it.id);
      // let the treeview register the loaded children before opening them
      await this.$nextTick();
      this.open = Array.from(new Set([...this.open, ...toOpen]));
      this.pathSearchLoading = false;
      if (found.length > 0) this.scrollToItem(found[0].id);
    },
    // scroll only the panel list (scrollIntoView would also scroll the page)
    scrollToItem(id, tries = 10) {
      setTimeout(() => {
        const container = this.$el.querySelector(
          '.plugin-spinal-linker-layout'
        );
        const el = this.$el.querySelector(`[data-linker-id="${id}"]`);
        if (!container || !el || el.offsetParent === null) {
          if (tries > 0) this.scrollToItem(id, tries - 1);
          return;
        }
        const top =
          el.getBoundingClientRect().top -
          container.getBoundingClientRect().top;
        container.scrollTop += top - container.clientHeight / 2;
      }, 150);
    },
    getInspectorUrl(serverId) {
      return `/html/graph-inspector/?id=${serverId}`;
    },
    onToggleSearch() {
      this.searchOpen = !this.searchOpen;
      if (!this.searchOpen) {
        this.search = '';
      }
    },
    refreshNodeRelations() {
      const node = FileSystem._objects[this.selectId];
      const res = {};
      if (node && node.children) {
        for (const [type, relationMap] of node.children) {
          for (const name of relationMap.keys()) {
            if (!res[name]) res[name] = [];
            res[name].push(type);
          }
        }
      }
      this.nodeRelations = res;
    },
    // the type used to add a child: the existing relation's type if any
    getRelationTypeToUse() {
      const types = this.nodeRelations[this.relationName];
      if (!types || types.length === 0) return this.relationType;
      return types.includes(this.relationType) ? this.relationType : types[0];
    },
    async onRelationNameChange(val) {
      const name = typeof val === 'string' ? val.trim() : '';
      if (!name || name === this.relationName) return;
      // let the relationTypeItems watcher pick the existing relation's type
      await this.$nextTick();
      this.reloadWithProxyVal(name);
    },
    onRelationTypeChange() {
      this.reloadWithProxyVal(this.relationName);
    },
    onToggleInContext() {
      this.inContextProxy = !this.inContextProxy;
      this.reloadWithProxyVal(this.relationName);
    },
    async reloadWithProxyVal(relationName) {
      const name =
        typeof relationName === 'string' && relationName.trim()
          ? relationName.trim()
          : this.proxyRelationNameStr;
      if (!name) return;
      this.loadingUpdateRelations = true;
      try {
        this.relationName = name;
        this.proxyRelationName = name;
        this.relationType = this.proxyRelationType;
        this.inContext = this.inContextProxy;
        relationCache.name = this.relationName;
        relationCache.type = this.relationType;
        relationCache.inContext = this.inContext;
        this.refreshNodeRelations();
        const sourceNode = FileSystem._objects[this.selectId];
        // getChildren returns the children of every relation type with that name
        const childrenfromRel = await sourceNode.getChildren(name);
        const linkedIds = childrenfromRel.map((child) => child._server_id);
        const linkedInContextIds = [];
        const contextNode = FileSystem._objects[this.contextId];
        const childrenInContext = await sourceNode.getChildrenInContext(
          contextNode,
          name
        );
        for (const child of childrenInContext) {
          if (linkedIds.includes(child._server_id)) {
            linkedInContextIds.push(child._server_id);
          }
        }
        this.linkedIds = linkedIds;
        this.linkedInContextIds = linkedInContextIds;
        this.updateLinkedStates();
      } catch (e) {
        console.error(e);
      } finally {
        this.loadingUpdateRelations = false;
      }
    },
    updateLinkedStates() {
      const updateState = (item) => {
        if (this.linkedIds.find((id) => id === item.id)) {
          item.linkedState = 1;
        } else {
          item.linkedState = 2;
        }
        if (item.children) {
          item.children.forEach((child) => updateState(child));
        }
      };
      this.items.forEach((item) => updateState(item));
    },
    async linkNode(target) {
      const targetNode = FileSystem._objects[target.id];
      const sourceNode = FileSystem._objects[this.selectId];
      const relationType = this.getRelationTypeToUse();
      try {
        if (this.inContext) {
          const contextNode = FileSystem._objects[this.contextId];
          await sourceNode.addChildInContext(
            targetNode,
            this.relationName,
            relationType,
            contextNode
          );
          this.linkedInContextIds.push(targetNode._server_id);
        } else {
          await sourceNode.addChild(targetNode, this.relationName, relationType);
        }
        target.linkedState = 1;
        this.linkedIds.push(target.id);
      } catch (e) {
        console.error(e);
      }
      // the relation may have just been created
      this.refreshNodeRelations();
    },
    // remove the target from every relation type holding it under relationName
    async removeLink(sourceNode, targetNode) {
      const targetId = targetNode.getId().get();
      const relations = [];
      for (const [type, relationMap] of sourceNode.children) {
        if (!relationMap.has(this.relationName)) continue;
        relations.push([type, relationMap.getElement(this.relationName)]);
      }
      // (a relation past 256 children does not list them with its node on a converted hub: asked to the hub)
      const idsOfRelations = await Promise.all(
        relations.map(([, relation]) => relationChildrenIds(relation))
      );
      const promises = [];
      relations.forEach(([type], index) => {
        if (idsOfRelations[index].includes(targetId)) {
          promises.push(
            sourceNode.removeChild(targetNode, this.relationName, type)
          );
        }
      });
      await Promise.all(promises);
    },
    async unlinkNode(target) {
      const targetNode = FileSystem._objects[target.id];
      const sourceNode = FileSystem._objects[this.selectId];
      try {
        await this.removeLink(sourceNode, targetNode);
        target.linkedState = 2;
        this.linkedIds = this.linkedIds.filter((id) => id !== target.id);
        this.linkedInContextIds = this.linkedInContextIds.filter(
          (id) => id !== target.id
        );
      } catch (e) {
        console.error(e);
      }
    },
    async unlinkNodes(idsToUnlink) {
      const sourceNode = FileSystem._objects[this.selectId];
      await Promise.all(
        idsToUnlink.map((id) =>
          this.removeLink(sourceNode, FileSystem._objects[id]).catch((e) =>
            console.error(e)
          )
        )
      );
      await this.reloadWithProxyVal();
    },
    createItem(node, context) {
      const item = {
        id: node._server_id,
        name: node.info.name.get(),
        contextId: context._server_id,
        linkedState: 0, //  1: linked, 2: not linked
        children: [],
      };
      if (this.linkedIds.find((id) => id === node._server_id)) {
        item.linkedState = 1;
      } else {
        item.linkedState = 2;
      }
      return item;
    },
    // keep the cached tree (loaded children, open nodes) and only sync the
    // list of contexts with the graph
    async refreshContextItems() {
      const graph = SpinalGraphService.getGraph();
      const contexts = await graph.getChildren();
      const previous = new Map(this.items.map((item) => [item.id, item]));
      this.items = contexts.map((context) => {
        const item = previous.get(context._server_id);
        if (item) {
          item.name = context.info.name.get();
          return item;
        }
        return this.createItem(context, context);
      });
      const existingIds = new Set();
      const collect = (item) => {
        existingIds.add(item.id);
        if (item.children) item.children.forEach(collect);
      };
      this.items.forEach(collect);
      this.open = this.open.filter((id) => existingIds.has(id));
    },
    opened: async function (option) {
      const relationName = relationCache.name || option.relationName;
      this.relationName = relationName;
      this.proxyRelationName = relationName;
      this.relationSearch = null;
      this.defaultRelationType =
        relationCache.type ||
        option.relationType ||
        SPINAL_RELATION_PTR_LST_TYPE;
      this.inContext = relationCache.inContext;
      const node = SpinalGraphService.getRealNode(option.selectedNode.id.get());
      const contextNode = SpinalGraphService.getRealNode(
        option.selectedContext.id.get()
      );
      this.selectId = node._server_id;
      this.contextId = contextNode._server_id;
      this.refreshNodeRelations();
      // use the existing relation's type when the node already has it
      const types = this.nodeRelations[relationName] || [];
      this.relationType = types.includes(this.defaultRelationType)
        ? this.defaultRelationType
        : types[0] || this.defaultRelationType;
      this.proxyRelationType = this.relationType;
      this.inContextProxy = this.inContext;
      await this.refreshContextItems();
      await this.reloadWithProxyVal();
      if (this.isPathSearch) this.searchPath(this.search);
    },
    closed: function () {},
    removed: function () {},
    async loadChildren(item) {
      const node = FileSystem._objects[item.id];
      const context = FileSystem._objects[item.contextId];
      const children = (await node?.getChildrenInContext(context)) || [];
      const items = children.map((child) => this.createItem(child, context));
      if (items.length === 0) {
        delete item.children;
        return null;
      }
      item.children = items;
      return items;
    },
  },
};
</script>
<style>
.plugin-spinal-linker * {
  box-sizing: border-box;
}
.plugin-spinal-linker .plugin-spinal-linker-toolbar .v-toolbar__content {
  display: flex;
  justify-content: space-between;
  padding: 0 8px 0 12px;
}
.plugin-spinal-linker
  .plugin-spinal-linker-toolbar
  .v-btn.plugin-spinal-linker-search-btn {
  margin: 0 0 0 8px;
  flex: 0 0 auto;
}
.plugin-spinal-linker
  .plugin-spinal-linker-search
  .v-input--is-focused
  .v-input__slot {
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.3) !important;
}
.plugin-spinal-linker .plugin-spinal-linker-title {
  min-width: 0;
  flex: 1 1 auto;
  margin: 0;
  line-height: 1.2;
}
.plugin-spinal-linker .plugin-spinal-linker-title-context {
  font-size: 11px;
  opacity: 0.7;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
.plugin-spinal-linker .plugin-spinal-linker-title-node {
  font-size: 15px;
  font-weight: 500;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
.plugin-spinal-linker .plugin-spinal-linker-search {
  flex: 1 1 auto;
  margin: 0;
}
.plugin-spinal-linker
  .plugin-spinal-linker-search
  .v-text-field.v-text-field--solo
  .v-input__control {
  min-height: 34px;
}
.plugin-spinal-linker .plugin-spinal-linker-search input {
  font-size: 13px;
}
.plugin-spinal-linker
  .plugin-spinal-linker-layout
  .plugin-spinal-linker-treeview
  .v-treeview-node__label {
  width: 50px;
  overflow: hidden;
  display: block;
  white-space: nowrap;
  text-overflow: ellipsis;
}
</style>

<style>
/*
 * The viewer has no [data-app] element, so Vuetify menus cannot be detached:
 * they are attached to their field (attach prop) and live inside the panel.
 * Beat the app's ".md-theme-default a:not(.md-button)" link color.
 */
.plugin-spinal-linker .plugin-spinal-linker-menu .v-list {
  background-color: #424242;
}
.plugin-spinal-linker .plugin-spinal-linker-menu a.v-list__tile,
.plugin-spinal-linker .plugin-spinal-linker-menu a.v-list__tile:hover {
  color: inherit;
  text-decoration: none;
}
.plugin-spinal-linker .plugin-spinal-linker-menu .v-list__tile__sub-title {
  color: rgba(255, 255, 255, 0.6);
}
</style>

<style scoped>
.plugin-spinal-linker {
  width: 100%;
  height: calc(100% - 20px);
  overflow: hidden;
}
.spinal-linker-label-name {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.plugin-spinal-linker-layout {
  height: calc(100% - 83px);
  overflow: auto;
  display: block;
}
.plugin-spinal-linker-relation-bar {
  display: flex;
  align-items: center;
  margin-bottom: 4px;
}
.plugin-spinal-linker-relation-name {
  flex: 1 1 auto;
  min-width: 0;
  margin: 0;
  padding: 0;
}
.plugin-spinal-linker-relation-type {
  flex: 0 0 78px;
  margin: 0 0 0 8px;
  padding: 0;
  font-size: 13px;
}
.plugin-spinal-linker-context-btn {
  margin-left: 4px !important;
}
.plugin-spinal-linker-path-match {
  color: #ffb300;
  font-weight: 500;
}
.plugin-spinal-linker-path-msg {
  padding: 4px 0;
  font-size: 12px;
  color: #ff8a80;
}
.plugin-spinal-linker-row-actions {
  display: flex;
  align-items: center;
}
.v-btn.plugin-spinal-linker-row-btn {
  margin: 0;
  width: 24px;
  height: 24px;
}
.plugin-spinal-linker-legend-item {
  padding: 2px 8px;
}
.plugin-spinal-linker-legend {
  height: 31px;
}
</style>
