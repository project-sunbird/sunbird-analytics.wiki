### Purpose

* Design the user profile and device profile for future enhancements

### Summary

* Update the current Device_Profile Table
* Create Extended User Profile 

### Telemetry Sources for designing the schemas
**User Profile**
* AUDIT Events
* create user api 

**Device Profile**
* device register api
* devicesummarizer data product


### Schema Design

```sql
#Schema of User Profile

TABLE user_profile (
   userid text,
   userrole text,
   usertype text,
   sign_in_type text,
   user_state text,
   user_district text,
   user_block text,
   first_access timestamp,
   last_access timestamp,
   device_ids list<text>,
   last_updatedBy_product text,     // which product updates the table
   last_content_played text,
   updating_products list<text>,
   latest_device_accessed text,
   total_ts bigint,
   PRIMARY KEY (userid)
);
```

```sql
#Schema of Device Profile

TABLE device_profile (
   device_id text PRIMARY KEY,
    avg_ts double,
    city text,
    country text,
    country_code text,
    device_spec map<text, text>,
    district_custom text,
    first_access timestamp,
    last_access timestamp,
    state text,
    state_code text,
    state_code_custom text,
    state_custom text,
    total_launches bigint,
    total_ts double,
    uaspec map<text, text>,
    updated_date timestamp,
    last_updatedby_product text,
    updating_products list<text>,
    user_count bigint,
    producer_id text,
    producer_version text,
    fcm text
);
```

### Design Flow

* 






