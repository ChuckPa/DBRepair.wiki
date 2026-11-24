* COUNt - (Option 30): Show Record Counts of the Main Database
  * **Overview:** Lists every table in the main database with its number of records, followed by the total number of records in the database. Useful to see where the size of a database comes from.

  * **Availability:** Not shown on the on-screen menu (space considerations), but it is a valid command: type `count` or `30`. Does not require Plex Media Server to be stopped; the main database is opened read-only.

  * **Safety status:** Safe — read-only.

  * **Sample Output:**
    ```text
    Enter command # -or- command name (4 char min) : count

    Fetching table record counts...

                              Table Name Record Count
    ------------------------------------ ---------------
                                accounts 11
                              activities 5617
                                   blobs 0
                         custom_channels 0
                                 devices 12
                             directories 3443
                    download_queue_items 0
                         download_queues 0
                 external_metadata_items 2107
               external_metadata_sources 4
                           hub_templates 0
             library_section_permissions 0
                        library_sections 3
                              locatables 0
                         location_places 0
                               locations 0
                          locations_node 1
                        locations_parent 0
                         locations_rowid 0
                             media_grabs 0
                     media_item_settings 0
                             media_items 47302
                     media_part_settings 0
                             media_parts 47302
                media_provider_resources 0
                   media_stream_settings 0
                           media_streams 91459
                     media_subscriptions 0
     metadata_agent_provider_group_items 7
          metadata_agent_provider_groups 7
                metadata_agent_providers 9
                  metadata_item_accounts 0
               metadata_item_clusterings 0
                  metadata_item_clusters 0
           metadata_item_setting_markers 0
                  metadata_item_settings 10383
                     metadata_item_views 971
                          metadata_items 33309
                      metadata_relations 8838
     metadata_subscription_desired_items 0
                   play_queue_generators 0
                        play_queue_items 0
                             play_queues 1
                         plugin_prefixes 2
                                 plugins 13
                             preferences 2
                   remote_id_translation 0
                       schema_migrations 443
                       section_locations 7
                spellfix_metadata_titles 15440
          spellfix_metadata_titles_vocab 15440
                     spellfix_tag_titles 112335
               spellfix_tag_titles_vocab 112335
                    statistics_bandwidth 288
                        statistics_media 0
                    statistics_resources 0
                                taggings 403351
                                    tags 109416
                versioned_metadata_items 0
                           view_settings 0
    ------------------------------------ ---------------
                     TOTAL DATABASE ROWS 1019858

    ```

***
[[Back|Menu]]
