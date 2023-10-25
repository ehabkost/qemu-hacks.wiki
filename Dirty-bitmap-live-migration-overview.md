## Data flow

WIP

```mermaid
graph TB
  subgraph libvirt
    direction TB

    blockDirtyBitmaps["qemuMigrationCookie.blockDirtyBitmaps"]
    subgraph qemuMigrationParams
      blockDirtyBitmapMapping
      subgraph caps
        QEMU_MIGRATION_CAP_BLOCK_DIRTY_BITMAPS
      end
    end

    blockDirtyBitmaps --> qemuMigrationCookieBlockDirtyBitmapsToParams("qemuMigrationCookieBlockDirtyBitmapsToParams()")
    qemuMigrationCookieBlockDirtyBitmapsToParams --> mapping["virJSONValue mapping"] --> qemuMigrationParamsSetBlockDirtyBitmapMapping
    qemuMigrationParamsSetBlockDirtyBitmapMapping("qemuMigrationParamsSetBlockDirtyBitmapMapping()")
    qemuMigrationParamsSetBlockDirtyBitmapMapping --> blockDirtyBitmapMapping
    qemuMigrationParamsSetBlockDirtyBitmapMapping --> QEMU_MIGRATION_CAP_BLOCK_DIRTY_BITMAPS
    blockDirtyBitmapMapping --> qemuMigrationParamsToJSON("qemuMigrationParamsToJSON()")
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