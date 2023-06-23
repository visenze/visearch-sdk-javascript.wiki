# Migration from v3 to v4.

The v4 SDK introduces a number of breaking changes, so if you're migrating from v3 you can refer this guide for a smoother transition.

## Users

## Initialization

Old:

```javascript
import ViSearch from 'visearch-javascript-sdk';

const { visearch } = new ViSearch();
```

New:

```javascript
import ViSearch from 'visearch-javascript-sdk';

const visearchClient = ViSearch();
...

const visearch = ViSearch();
```

### APIs

Below is the list of APIs change.

| Old | New |
|:---|:---|
| send | sendEvent |
| send_events | sendEvents |
| product_search_by_image | productSearchByImage |
| product_search_by_id | productSearchById |
| product_search_by_id_by_post | productSearchByIdByPost |
| product_recommendations | productRecommendations |
| product_recommendations_by_post | productRecommendationsByPost |
| set_uid | setUid |
| get_uid | getUid |
| set_sid | getSid |
| get_last_query_id | getLastQueryId |
| get_session_time_remaining | getSessionTimeRemaining |
| get_default_tracking_params | getDefaultTrackingParams |
| reset_session | resetSession |
| resize_image | resizeImage |
| generate_uuid | generateUuid |







