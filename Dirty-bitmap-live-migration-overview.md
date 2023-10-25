## Data flow

WIP

```mermaid
graph TB
    subgraph QEMU
    QMP
    query_named_block_nodes("query-named-block-nodes")
    QMP --> query_named_block_nodes
    subgraph MigrationState
      subgraph parameters
        block_bitmap_mapping
      end
      subgraph enabled_capabilities
        MIGRATION_CAPABILITY_DIRTY_BITMAPS
      end
    end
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
    qemuMigrationParamsToJSON --> params["virJSONValue params"] --> qemuMigrationParamsApply
    qemuMigrationParamsApply("qemuMigrationParamsApply()")
  end

```