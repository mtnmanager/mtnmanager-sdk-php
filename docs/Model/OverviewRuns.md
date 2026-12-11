# OverviewRuns

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**open** | **int** | Number of runs currently open.  Not included if the runs status feature is disabled. | [optional]
**groomed** | **int** | Number of runs groomed since the resort last closed (see &#x60;groomed_today&#x60;).  Closed runs are not counted.  Not included if the runs grooming feature is disabled. | [optional]
**total** | **int** | Total number of runs at the resort. |
**open_acres** | **int** | Total acres of open runs.  Not included if acres are not tracked or the runs status feature is disabled. | [optional]
**total_acres** | **int** | Total acres of all runs.  Not included if acres are not tracked. | [optional]
**updated_at** | **\DateTime** | When the most recent update to run status or grooming was made: the  latest of the runs&#39; own updates and their &#x60;last_groomed&#x60;. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
