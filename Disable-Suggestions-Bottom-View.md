### To Disable Suggestions Bottom View please Do the following

```
// First create BabatorViewController instance
@property (nonatomic, strong) BabatorViewController *babtorViewController;
_babtorViewController = [[BabatorViewController alloc] initWithAPIKey:_{YOUR_API_KYE}_];

// Then Disable Suggestions Bottom View
_babtorViewController.disableSuggestionsBottomView = YES;

// Only Then call loadBabatorRecommendationsInto
[_babtorViewController loadBabatorRecommendationsInto:self];
```