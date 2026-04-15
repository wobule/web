# Log

> 時間線記錄。每條紀錄都用 `## [YYYY-MM-DD] <type> | <title>` 開頭,方便 grep。
> Type 包含:`ingest`(導入)、`lint`(健康檢查)、`journal`(日記)、`morning-manual`(晨間反思)。
> 例:`grep "^## \[" log.md | tail -20` 可看最近 20 條活動。

## [vault 初始化] init | 鷹架建立

從 `vault-template/` bootstrap。等待第一份 raw source。
