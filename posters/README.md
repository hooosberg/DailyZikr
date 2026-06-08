# Daily Zikr Posters

Public website posters synced from App Store final screenshot posters.

Current folders:

- `en/01.webp ... 05.webp`
- `ar/01.webp ... 05.webp`
- `id/01.webp ... 05.webp`
- `zh-Hans/01.webp ... 05.webp`

Source:

`/Users/maohuhu/Desktop/编程项目/开发项目/DailyZikr/resources/app-store-creatives/final/<locale>/6.9`

Generated with:

```bash
python3 /Users/maohuhu/Desktop/编程项目/市场推广员/03_素材与上架/上架资料/上架助手_共享专员/scripts/sync_final_posters_to_github.py \
  --project-root /Users/maohuhu/Desktop/编程项目/开发项目/DailyZikr \
  --device 6.9 \
  --locale-map en-US:en,ar-SA:ar,id:id,zh-Hans:zh-Hans \
  --count 5 \
  --format webp \
  --web-width 660
```
