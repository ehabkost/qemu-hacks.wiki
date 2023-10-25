## Data flow

WIP

```mermaid
graph TB
    subgraph QEMU
    subgraph QMP
      query_named_block_nodes("query-named-block-nodes")
      migrate_set_parameters("migrate-set-parameters")
      migrate_set_capabilities("migrate-set-capabilities")
      query_migrate_capabilities("query-migrate-capabilities")
    end
    subgraph MigrationState
      subgraph parameters
        block_bitmap_mapping
      end
      subgraph enabled_capabilities
        MIGRATION_CAPABILITY_DIRTY_BITMAPS
      end
    end
    migrate_set_parameters --> parameters
    migrate_set_capabilities --> enabled_capabilities
  end
  subgraph libvirt
    direction TB

    blockDirtyBitmaps["qemuMigrationCookie.blockDirtyBitmaps"]
    subgraph qemuMigrationParams
      blockDirtyBitmapMapping["virJSONValue blockDirtyBitmapMapping"]
      subgraph caps
        QEMU_MIGRATION_CAP_BLOCK_DIRTY_BITMAPS
      end
    end

    subgraph virDomainObj
      disks
    end
    virDomainObj --> qemuMigrationSrcBeginPhaseBlockDirtyBitmaps
    qemuBlockGetNamedNodeData("qemuBlockGetNamedNodeData()")
    query_named_block_nodes --> qemuMonitorJSONQueryNamedBlockNodes("qemuMonitorJSONQueryNamedBlockNodes()") --> qemuMonitorJSONBlockGetNamedNodeData("qemuMonitorJSONBlockGetNamedNodeData()") --> nodes["virJSONValue nodes"] --> qemuMonitorJSONBlockGetNamedNodeDataJSON("qemuMonitorJSONBlockGetNamedNodeDataJSON()") --> qemuMonitorBlockGetNamedNodeData --> qemuBlockGetNamedNodeData

    subgraph blockNamedNodeData["GHashTable blockNamedNodeData"]
      subgraph qemuBlockNamedNodeData
        bitmaps
      end
    end
    qemuBlockGetNamedNodeData --> blockNamedNodeData --> qemuMigrationSrcBeginPhaseBlockDirtyBitmaps
    qemuMigrationSrcBeginPhaseBlockDirtyBitmaps("qemuMigrationSrcBeginPhaseBlockDirtyBitmaps()")
    qemuMigrationSrcBeginPhaseBlockDirtyBitmaps --> blockDirtyBitmaps --> qemuMigrationCookieBlockDirtyBitmapsToParams
    qemuMigrationCookieBlockDirtyBitmapsToParams("qemuMigrationCookieBlockDirtyBitmapsToParams()")
    qemuMigrationCookieBlockDirtyBitmapsToParams --> mapping["virJSONValue mapping"] --> qemuMigrationParamsSetBlockDirtyBitmapMapping
    qemuMigrationParamsSetBlockDirtyBitmapMapping("qemuMigrationParamsSetBlockDirtyBitmapMapping()")
    qemuMigrationParamsSetBlockDirtyBitmapMapping --> blockDirtyBitmapMapping
    qemuMigrationParamsSetBlockDirtyBitmapMapping --> QEMU_MIGRATION_CAP_BLOCK_DIRTY_BITMAPS
    blockDirtyBitmapMapping --> qemuMigrationParamsToJSON("qemuMigrationParamsToJSON()")
    qemuMigrationParamsToJSON --> params["virJSONValue params"] --> qemuMonitorSetMigrationParams
    qemuMonitorSetMigrationParams("qemuMonitorSetMigrationParams()") --> qemuMonitorJSONSetMigrationParams("qemuMonitorJSONSetMigrationParams()") --> migrate_set_parameters
    subgraph qemuMigrationParamsApply
      qemuMigrationParamsApply_caps["virJSONValue caps"]
    end
    subgraph qemuDomainObjPrivate
      migrationCaps
    end
    
    query_migrate_capabilities --> qemuMonitorJSONGetMigrationCapabilities
    qemuMonitorJSONGetMigrationCapabilities("qemuMonitorJSONGetMigrationCapabilities()") --> qemuMonitorGetMigrationCapabilities
    qemuMonitorGetMigrationCapabilities("qemuMonitorGetMigrationCapabilities()") --> qemuMigrationCapsCheck
    qemuMigrationCapsCheck("qemuMigrationCapsCheck()") --> migrationCaps
    qemuMigrationCapsToJSON("qemuMigrationCapsToJSON()")
    migrationCaps --> qemuMigrationCapsToJSON
    caps --> qemuMigrationCapsToJSON
    qemuMigrationCapsToJSON --> qemuMigrationParamsApply_caps
    qemuMigrationParamsApply_caps --> qemuMonitorSetMigrationCapabilities("qemuMonitorSetMigrationCapabilities()") --> qemuMonitorJSONSetMigrationCapabilities("qemuMonitorJSONSetMigrationCapabilities()") --> migrate_set_capabilities
  end

```