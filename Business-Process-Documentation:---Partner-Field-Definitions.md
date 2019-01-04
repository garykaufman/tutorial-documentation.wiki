## Introduction

* There are a number of calculated / derived fields within the Partner table that are used to assist with the scale and quality of a Partner's business.  
* All of these fields are updated via the overnight processes and are set within the **_GenieNew.jcl_** Equinox method.
* For each Partner the counts are accumulated and set

## Field descriptions

| Column Name | Description | Type | Decimal Places |
|----|----|----|----|
| ExNoPCustomers [(definition)](#ExNoPCustomers)| Number of live and pending eligible personal Customers belonging to the Partner | number| 0 DP |
| ExNoVirtPCusts [(definition)](#ExNoVirtPCusts)| Number of virtual Customers belonging to the Partner | number| 0 DP |
| ExCDPCustomers [(definition)](#ExCDPCustomers)| Number of CDP Customers belonging to the Partner | number| 0 DP |
| ExPerCustsOther [(definition)](#ExPerCustsOther)| Number of other Customers belonging to the Partner | number| 0 DP |
| ExNoTCustomers [(definition)](#ExNoTCustomers)| Total number Customers belonging to the Partner | number| 0 DP |
| ExNoEOCustomers [(definition)](#ExNoEOCustomers)| Number of energy only Customers belonging to the Partner | number| 0 DP |
| ExNoPLCustomers [(definition)](#ExNoPLCustomers)| Number of live Personal Customers belonging to the Partner (sub-set of ExNoPCustomers) | number| 0 DP |
| ExCDPZeroEligSvs [(definition)](#ExCDPZeroEligSvs)| Number of CDP Customers with no eligible to the Partner (sub-set of ExCDPCustomers) | number| 0 DP |
| ExGroupVol [(definition)](#ExGroupVol)| Number of Group Customers belonging to the Partner (based on the downline personal Customer count) | number| 0 DP |
| ExEOGroupVol [(definition)](#ExEOGroupVol)| Number of energy only Group Customers belonging to the Partner (based on the downline personal energy only Customer count) | number| 0 DP |
| ExTenantsPerCent [(definition)](#ExTenantsPerCent)| Percentage of Partner's Customers that are tenants | number| 2 DP |
| ExLMBBPoints [(definition)](#ExLMBBPoints)| Number of Business Builder points earned by Customer last month | number| 0 DP |
| ExTMBBPoints [(definition)](#ExTMBBPoints)| Number of Business Builder points earned by Customer this month | number| 0 DP |


## Field definitions

**_Note: For the Customers to count they must be either live (as of yesterday) or entered within the last 70 days to count_**

### ExNoPCustomers
This is the total number of Customers (including "virtual" Customers) that meet the following criteria:
* NOT CDP (referral Customers)
* CustEligibleSvs > 0 
* CustNewPPMOnly = false


### ExNoVirtPCusts
This is the number of virtual Customers belonging to the Partner, which is where:
```
[ExID <> CustExecID]
```

### ExCDPCustomers
This is the total number of "non-virtual" CDP (referral) Customers belonging to the Partner, which is where:
```
[CustRefReward = "03", "04", "06"]
```

### ExPerCustsOther
This is the total number of "non-virtual" Customers that are NOT CDP and do not have any eligible services (e.g. a pre-payment meter energy only Customer)


### ExNoTCustomers
This is the "total" number of Customers (including "virtual" Customers) belonging to the Partner and is calculated by:
```
ExNoTCustomers = ExNoPCustomers + ExCDPCustomers + ExPerCustsOther
```

### ExNoEOCustomers
This is the total number of live energy only Customers (including "virtual" Customers) belonging to the Partner (and is a sub-set of the ExNoPCustomers)
```
If (Left(CustServices, 9) = 0) and (Mid(CustServices, 10, 2) <> "00") Then
```

### ExNoPLCustomers
This is the total number of live Customers (including "virtual" Customers) belonging to the Partner (and is a sub-set of the ExNoPCustomers)

### ExCDPZeroEligSvs
This is the total number of "non-virtual" CDP (referral) no eligible service Customers belonging to the Partner, which is where:
```
[CustRefReward = "03", "04", "06"] and CustEligibleSvs = 0
```

### ExGroupVol
This is the total number of Group Customers (based on each Partner's ExNoPCustomers volumes) in the Partner's downline (including the Partner's own Customers)

_Note: If an ID in your downline achieves a higher status than you, for the purposes of calculating your total group Customer numbers, only 25% of the Customers in their group will be included in your group numbers_

### ExEOGroupVol
This is the total number of energy only Group Customers (based on each Partner's ExNoEOCustomers volumes) in the Partner's downline (including the Partner's own energy only Customers)

_Note: If an ID in your downline achieves a higher status than you, for the purposes of calculating your total group energy only Customer numbers, only 25% of the energy only Customers in their group will be included in your group numbers_


### ExTenantsPerCent
In order to calculate the Partner's tenancy percentage we need to populate / calculate the variables:

```
|Select all live Customers under the Partner or 
|non-live Customers entered in the last 70 days...
If CustLiveDate <> '' And ChrList(CustServices, "0 ", FALSE) < Len(CustServices) \
Or CustLiveDate = '' and CustDateEntered >= Today - 70 Then
	|Ignore CDP Customers (referrals)...
	If not(CustRefReward = "03", "04", "06") Then
		|Only residential accounts...
		If CustBillingGroup = 1, 3 Then
			|Tenancy percentage calculations (call public procedure)...
			ppLR_CommisTenantCheck CustAccountNo, CustOwnOrTenant, sTenant
			Switch UpperCase(sTenant)
				Case "T"
					If CustNewTenant = 0 Then
						|Established Tenant has been with us for 2+ years...
						nEstablished += 1
					Else
						|Take the number of all Personal Customers
						|i.e. ([ExNoPCustomers live + pending] + dead)...
						If nNoPCustomers + nDeadCusts > 10 Then
							nTenants += 1
						Else
							|This flags any of the Partner's first 10 Customers
							|that are tenants so as to reduce the Tenancy %...
							nEarlyTenants += 1
						End If
					End If
				Case "U"
					nUnknowns += 1
			End Switch
		End If
	End If
End If
```

Then the Tenancy % is worked out as follows:

```
If nNoPCustomers - nUnknowns - nEstablished - nEarlyTenants > 0 Then
	ExTenantsPerCent = nTenants * 100 / (nNoPCustomers - nUnknowns - nEstablished - nEarlyTenants)
Else
	ExTenantsPerCent = 0
End If
```

***

### ExLMBBPoints
This is the primary field for storing the previous month's activity points and is effectively used for the commission run calculations via the field **_CHBBPoints_** and is calculated via a button ("Initialise ComHead Records") on the Commission run form (**_CommRun2.frm_**)
This field is also exported via the B2SMain.jcl method into SQL for consumption via the Partner websites
Every day, as part of the overnight processes, the number of points that a Partner has gathered from Customer sign-ups and Partner recruiting is calculated via the method **_GenieNew.jcl_**
Note: If we are within the first 10 days of the month then the process re-checks for activity in the previous month and adds this to the ExLMBBPoints field

### ExTMBBPoints
This is the current month's activity points for the purposes of Partner activity progress to date
This field is also exported via the B2SMain.jcl method into SQL for consumption via the Partner websites
Every day, as part of the overnight processes, the number of points that a Partner has gathered from Customer sign-ups and Partner recruiting is calculated via the method **_GenieNew.jcl_**

***

## Notes on BB Points:

### Partner BB Points
Partners can earn 1 x BB Point for any Partner they recruit in the activity month as long as the training has been done within 15 days of the recruited Partner joining (i.e. an EX0550 comment has been applied to the recruited Partner's account). 
However, if the Partner was gathered in the last 4 days of the previous month then the training requirement is ignored for the purposes of the calculating the Partner BB Points for the previous month.

**Scenario 1**: Bob joins on the 28-10-2018, then Bob **DOES NOT** need to have completed training when the BB points are calculated for the November 2018 commission run

**Scenario 2** Sue joins on the 27-10-2018, then Sue **DOES** need to have completed the training, via the EX0550 comment with 15 days of her joining date (i.e. by 11-11-2018), when the BB points are calculated for the November 2018 commission run

| Commission Period | Partner Joined | Training Completed on | BB Point? |
|----|----|----|----|
| November 2018 | 28-10-2018 | N/A | Yes |
| November 2018 | 22-10-2018 | 06-11-2018 | Yes |
| November 2018 | 22-10-2018 | 07-11-2018 | No |


### Customer BB Points
Partners can also earn a BB point if the Partner signs up an eligible Customer that has the requisite services.
The source of the sale must be via the Partner and NOT:
* TML
```
i) CustBillingGroup = 2
```
* Lapsed
```
i) CustEndDate <> null
```
* Cancelled
```
i) Custname contains "*canc", "* canc", "canc*", "canc *", "cancelled", "canceled"
```
* Customer Referral
```
i) CustRefReward = "03", "04", "06"
```
* Home Movers / New Occupier accounts
```
i) IsLookup(ComDate, "GN0130", xcComProbCode)
ii) LowerCase(CustEnteredBy) = "homemove"
```
* Entered by the Sales Team
```
i) LowerCase(CustComments) Contains "express connection"
ii) IsLookup(ComDate, "GN0223", xcComProbCode)
```
* Change of user
```
i) IsLookup(ComDate, "00200", xcComProbCode)
ii) IsLookup(ComDate, "GN0100", xcComProbCode)
iii) IsLookup(ComDate, "GN0300", xcComProbCode) And Lookup(ComStatus, "GN0300", xcComProbCode) <> 7
```
* Returning Customer
```
i) ppIsNewCustomer_Sub ldRunDate, lsOrigCustAccountNo, llIsNewCustomer
... and llIsNewCustomer returns False
```

Assuming that the above is OK, then the services ordered / connected are checked...

Eligible services means that the Customer is NOT:
* Mobile only
* Pre-pay energy only
* NGN only

The eligible services are counted (as true or false) if they are home phone (HP), broadband (BB), mobile and gas / electricity (energy) which therefore counts as up to a maximum 4 eligible service points.

After the services are counted, further checks are done to make sure that each of the services are not cancelled (via CLIEndDate <> null and by cross-referencing the GAS table statuses)

If, after the revised count, the number of services is 1 then checks are made to see if the single service is PPM or mobile and if so then the number of services reduces to zero = 0 BB points (otherwise, 1 BB point is awarded)


| Commission Period | Customer Joined | Source of account | Non Energy Service(s) | Energy Service(s) | Lapsed or Cancelled ? | BB Point? |
|----|----|----|----|----|----|----|
| November 2018 | 02-10-2018 | New Occupier | No | Credit | No | No |
| November 2018 | 12-10-2018 | Sale Team | HP + BB | No | No | No |
| November 2018 | 22-10-2018 | Partner | Mobile | No | Yes | No |
| November 2018 | 24-10-2018 | Partner | Mobile | Credit + PPM | No | Yes |
| November 2018 | 04-10-2018 | Partner | Mobile + HP + BB | No | No | Yes |
| November 2018 | 13-10-2018 | Partner | Mobile + HP + BB | No | Yes | No |
| November 2018 | 07-10-2018 | Partner | NGN | Credit | No | Yes |
| November 2018 | 10-10-2018 | Partner | Mobile + HP + BB | PPM | No | Yes |
| November 2018 | 30-10-2018 | Partner | No | PPM | No | No |
| November 2018 | 30-10-2018 | Referral | Mobile + HP + BB | Credit | No | No |


***
