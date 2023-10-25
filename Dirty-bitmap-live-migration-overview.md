## Data flow

WIP

```mermaid
graph TB
  subgraph libvirt
    direction TB

    blockDirtyBitmaps["qemuMigrationCookie.blockDirtyBitmaps"]
    subgraph qemuMigrationParams
      blockDirtyBitmapMapping["virJSONValue blockDirtyBitmapMapping"]
      subgraph caps
        QEMU_MIGRATION_CAP_BLOCK_DIRTY_BITMAPS
      end
    end

    virDomainObj --> qemuMigrationSrcBeginPhaseBlockDirtyBitmaps
    qemuBlockGetNamedNodeData("qemuBlockGetNamedNodeData()")
    qemuBlockGetNamedNodeData --> blockNamedNodeData["GHashTable blockNamedNodeData"] --> qemuMigrationSrcBeginPhaseBlockDirtyBitmaps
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
  subgraph QEMU
    subgraph MigrationState
      subgraph parameters
        block_bitmap_mapping
      end
      subgraph enabled_capabilities
        MIGRATION_CAPABILITY_DIRTY_BITMAPS
      end
    end
  end
```