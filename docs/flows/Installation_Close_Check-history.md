# Installation_Close_Check history

<!-- This page has been generated to be viewed with Zensical, you can not view it just as markdown . Activate content tabs following the doc at https://zensical.org/docs/ -->

=== "Dec 20, 2026 (Initial)"

    _Dec 20, 2026, by nicodemoulin in commit chore(monitoring): org state on 2026-12-20 20:27 for monitoring_orgfarm_a8b3f03a95_dev_ed_develop [skip ci]_

    
    ## Flow Diagram [(_View History_)](Installation_Close_Check-history.md)
    
    ![diagram](./Installation_Close_Check-history-1.svg)
    
    <!-- Flow description -->
    
    ## General Information
    
    |<!-- -->|<!-- -->|
    |:---|:---|
    |Object|Installation__c|
    |Process Type|Auto Launched Flow|
    |Trigger Type|Record Before Save|
    |Record Trigger Type|Update|
    |Label|Installation Close Check|
    |Status|Active|
    |Does Require Record Changed To Meet Criteria|✅|
    |Description|An installation cannot be closed without an install date.|
    |Environments|Default|
    |Interview Label|Installation Close Check {!$Flow.CurrentDateTime}|
    |BuilderType (PM)|LightningFlowBuilder|
    |CanvasMode (PM)|AUTO_LAYOUT_CANVAS|
    |Connector|[No_Install_Date](#no_install_date)|
    |Next Node|[No_Install_Date](#no_install_date)|
    
    
    #### Filters (logic: **and**)
    
    |Filter Id|Field|Operator|Value|
    |:-- |:-- |:--:|:--: |
    |1|Status__c|Equal To|Completed|
    
    
    ## Flow Nodes Details
    
    ### Err_get
    
    |<!-- -->|<!-- -->|
    |:---|:---|
    |Type|Custom Error|
    |Label|Err get|
    |Description|desc4|
    |Custom Error Messages|errorMessage: err get<br/>isFieldError: false<br/>|
    
    
    ### HI_still_open
    
    |<!-- -->|<!-- -->|
    |:---|:---|
    |Type|Custom Error|
    |Label|HI still open|
    |Description|Desc 3|
    |Custom Error Messages|errorMessage: HI still open<br/>isFieldError: false<br/>|
    
    
    ### Install_Date_Missing
    
    |<!-- -->|<!-- -->|
    |:---|:---|
    |Type|Custom Error|
    |Label|Install Date Missing|
    |Description|Refuses to close an installation that was never given an install date.|
    |Custom Error Messages|errorMessage: Set the install date before closing this installation.<br/>isFieldError: false<br/>|
    
    
    ### HI_found
    
    |<!-- -->|<!-- -->|
    |:---|:---|
    |Type|Decision|
    |Label|HI found ?|
    |Description|des2|
    |Default Connector Label|Default Outcome|
    
    
    #### Rule Yes (Yes)
    
    |<!-- -->|<!-- -->|
    |:---|:---|
    |Connector|[HI_still_open](#hi_still_open)|
    |Condition Logic|and|
    
    
    
    
    |Condition Id|Left Value Reference|Operator|Right Value|
    |:-- |:-- |:--:|:--: |
    |1|[Handover_Item](#handover_item)|Is Null|False|
    
    
    
    
    ### No_Install_Date
    
    |<!-- -->|<!-- -->|
    |:---|:---|
    |Type|Decision|
    |Label|No Install Date|
    |Description|Was the installation ever given an install date?|
    |Default Connector|[Handover_Item](#handover_item)|
    |Default Connector Label|Install date set|
    
    
    #### Rule Date_Missing (Date missing)
    
    |<!-- -->|<!-- -->|
    |:---|:---|
    |Connector|[Install_Date_Missing](#install_date_missing)|
    |Condition Logic|and|
    
    
    
    
    |Condition Id|Left Value Reference|Operator|Right Value|
    |:-- |:-- |:--:|:--: |
    |1|$Record.Install_Date__c|Is Null|True|
    
    
    
    
    ### Handover_Item
    
    |<!-- -->|<!-- -->|
    |:---|:---|
    |Type|Record Lookup|
    |Object|Handover_Item__c|
    |Label|Handover Item|
    |Description|desc3|
    |Assign Null Values If No Records Found|⬜|
    |Fault Connector|[Err_get](#err_get)|
    |Get First Record Only|✅|
    |Store Output Automatically|✅|
    |Connector|[HI_found](#hi_found)|
    
    
    #### Filters (logic: **and**)
    
    |Filter Id|Field|Operator|Value|
    |:-- |:-- |:--:|:--: |
    |1|Installation__c|Equal To|$Record.Id|
    |2|Is_Done__c|Equal To|⬜|
    
    
    
    
    
    
    
    
    ___
    
    _Documentation generated from branch monitoring_orgfarm_a8b3f03a95_dev_ed_develop by [sfdx-hardis](https://sfdx-hardis.cloudity.com), featuring [salesforce-flow-visualiser](https://github.com/toddhalfpenny/salesforce-flow-visualiser)_

