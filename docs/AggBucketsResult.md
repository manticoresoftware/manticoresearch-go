# AggBucketsResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Buckets** | Pointer to **interface{}** |  | [optional] 
**AfterKey** | Pointer to **map[string]interface{}** | Pagination cursor returned by composite aggregations | [optional] 
**Value** | Pointer to **interface{}** |  | [optional] 
**ValueAsString** | Pointer to **string** | String rendering of &#x60;value&#x60;, returned alongside it by &#x60;median_absolute_deviation&#x60;.  | [optional] 
**Values** | Pointer to **interface{}** |  | [optional] 

## Methods

### NewAggBucketsResult

`func NewAggBucketsResult() *AggBucketsResult`

NewAggBucketsResult instantiates a new AggBucketsResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAggBucketsResultWithDefaults

`func NewAggBucketsResultWithDefaults() *AggBucketsResult`

NewAggBucketsResultWithDefaults instantiates a new AggBucketsResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBuckets

`func (o *AggBucketsResult) GetBuckets() interface{}`

GetBuckets returns the Buckets field if non-nil, zero value otherwise.

### GetBucketsOk

`func (o *AggBucketsResult) GetBucketsOk() (*interface{}, bool)`

GetBucketsOk returns a tuple with the Buckets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuckets

`func (o *AggBucketsResult) SetBuckets(v interface{})`

SetBuckets sets Buckets field to given value.

### HasBuckets

`func (o *AggBucketsResult) HasBuckets() bool`

HasBuckets returns a boolean if a field has been set.

### SetBucketsNil

`func (o *AggBucketsResult) SetBucketsNil(b bool)`

 SetBucketsNil sets the value for Buckets to be an explicit nil

### UnsetBuckets
`func (o *AggBucketsResult) UnsetBuckets()`

UnsetBuckets ensures that no value is present for Buckets, not even an explicit nil
### GetAfterKey

`func (o *AggBucketsResult) GetAfterKey() map[string]interface{}`

GetAfterKey returns the AfterKey field if non-nil, zero value otherwise.

### GetAfterKeyOk

`func (o *AggBucketsResult) GetAfterKeyOk() (*map[string]interface{}, bool)`

GetAfterKeyOk returns a tuple with the AfterKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAfterKey

`func (o *AggBucketsResult) SetAfterKey(v map[string]interface{})`

SetAfterKey sets AfterKey field to given value.

### HasAfterKey

`func (o *AggBucketsResult) HasAfterKey() bool`

HasAfterKey returns a boolean if a field has been set.

### GetValue

`func (o *AggBucketsResult) GetValue() interface{}`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *AggBucketsResult) GetValueOk() (*interface{}, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *AggBucketsResult) SetValue(v interface{})`

SetValue sets Value field to given value.

### HasValue

`func (o *AggBucketsResult) HasValue() bool`

HasValue returns a boolean if a field has been set.

### SetValueNil

`func (o *AggBucketsResult) SetValueNil(b bool)`

 SetValueNil sets the value for Value to be an explicit nil

### UnsetValue
`func (o *AggBucketsResult) UnsetValue()`

UnsetValue ensures that no value is present for Value, not even an explicit nil
### GetValueAsString

`func (o *AggBucketsResult) GetValueAsString() string`

GetValueAsString returns the ValueAsString field if non-nil, zero value otherwise.

### GetValueAsStringOk

`func (o *AggBucketsResult) GetValueAsStringOk() (*string, bool)`

GetValueAsStringOk returns a tuple with the ValueAsString field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValueAsString

`func (o *AggBucketsResult) SetValueAsString(v string)`

SetValueAsString sets ValueAsString field to given value.

### HasValueAsString

`func (o *AggBucketsResult) HasValueAsString() bool`

HasValueAsString returns a boolean if a field has been set.

### GetValues

`func (o *AggBucketsResult) GetValues() interface{}`

GetValues returns the Values field if non-nil, zero value otherwise.

### GetValuesOk

`func (o *AggBucketsResult) GetValuesOk() (*interface{}, bool)`

GetValuesOk returns a tuple with the Values field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValues

`func (o *AggBucketsResult) SetValues(v interface{})`

SetValues sets Values field to given value.

### HasValues

`func (o *AggBucketsResult) HasValues() bool`

HasValues returns a boolean if a field has been set.

### SetValuesNil

`func (o *AggBucketsResult) SetValuesNil(b bool)`

 SetValuesNil sets the value for Values to be an explicit nil

### UnsetValues
`func (o *AggBucketsResult) UnsetValues()`

UnsetValues ensures that no value is present for Values, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


