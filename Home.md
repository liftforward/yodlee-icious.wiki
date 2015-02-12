Welcome to the yodlicious wiki!

TODO
- [ ] need a standard way of reporting errors given that the error response json is inconsistent
- [ ] create common method of involking the api requests
- [ ] create a common method of passing optional parameters to overwrite defaults
- [ ] allow for less verbose parameter names in optional hash passed to api methods
- [ ] logging and method of setting logger
- [ ] method of logging json output
- [ ] better method of configuring api client instances
- [ ] assertions that provided config is valid

API Methods
- [ ] Account/Summary/All
- [ ] activateItemAccount
- [ ] addItemForContentService1
- [x] addSiteAccount1
- [ ] categorizeTransactions
- [ ] clearUserTransactions
- [x] coblogin
- [ ] ​deactivateItemAccount
- [x] executeUserSearchRequest​
- [ ] getAllContentServices
- [x] getAllSiteAccounts
- [ ] getAllSites
- [ ] getContentServiceInfo1
- [ ] getContentServicesByContainerType2
- [x] getItemSummaries
- [x] getItemSummariesForSite
- [ ] getItemSummariesWithoutItemData
- [ ] getItemSummaryForItem1
- [ ] getLoginFormForContentService
- [ ] getMFAResponse
- [ ] getMFAResponseForSite
- [ ] getPopularSites
- [ ] getRefreshedUserItems
- [ ] getRefreshInfo1
- [ ] getSiteAccountMfaQuestionsAndAnswers
- [ ] getSiteAccounts
- [x] getSiteInfo
- [ ] getSiteLoginForm
- [ ] getSiteRefreshInfo
- [ ] getSuggestedSites
- [ ] getTransactionCategoryTypes
- [ ] getUserInfo
- [ ] getUserTransactionCategories
- [ ] getUserTransactions
- [ ] isItemRefreshing
- [x] login
- [ ] logout
- [ ] manageUserCategories
- [ ] putMFARequest
- [ ] putMFARequestForSite
- [ ] register3
- [ ] removeItem
- [ ] removeItemAccount
- [ ] removeSiteAccount
- [x] searchSite
- [ ] startRefresh7
- [ ] startSiteRefresh
- [ ] stopRefresh
- [ ] stopSiteRefresh
- [ ] unregister
- [ ] updateCredentialsForItem1
- [ ] updateEmail
- [ ] updateSiteAccountCredentials
- [ ] validateUser

Open Questions and uncertainty 
- [ ] should the api responses be mapped into a object model or just left as hashes?