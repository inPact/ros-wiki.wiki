These are the error codes returned from ros with descriptions.

ROS error code is 6 digits long, the first 3 is an HTTP-Status.


| code | name | description |
| ---- | ---- | ----------- |
| 400001 | MissingMandatoryParam | PARAM1 is required |
| 400002 | InvalidParamMaxValueExceeded | PARAM1 should not exceed PARAM2 characters |
| 400003 | SchemaValidationError | Validation of data to be saved failed. This is a general invalid-input error. See logs for details |
| 400004 | OrderInconsistency | order inconsistency |
| 400005 | BulkAmountDiscountsProhibited | Bulk amount discounts are not supported |
| 400006 | UndoTargetNotFound | undo target PARAM1 was not found in the order |
| 400009 | InvalidParameters | Invalid requests parameter: PARAM1 |
| 400010 | InvalidPaymentCancellation | Payment with ID PARAM1 is not a valid PARAM2 payment or does not contain a valid order ID to cancel |
| 400011 | NoValidDateRangePassedToReportQuery | No valid date range was provided for the "PARAM1" report query. |
| 400013 | InvalidOperation | General invalid action. Usually unsupported payments operations, or loyalty actions. See logs for details |
| 400014 | NewCustomerMustHavePhoneNumber | New Customer must include phone number |
| 400015 | InvalidPhoneNumber | Invalid phone number parameter. Country code is missing from site or parameter, or the parameter is ill-formatted. |
| 400016 | InvalidReportingItem | Reporting item "undefined" not found. |
| 400017 | ReportingItemAlreadyReportedByAnotherItem | Reporting item is not valid: item undefined cannot report as undefined because the following items already report as this item: ,,,,, |
| 400018 | ReportedItemAlreadyReportsToAnotherItem | Reporting item is not valid: item undefined: referenced item undefined already reports to item undefined |
| 400019 | CannotReportToSameItem | Reporting item is not valid: item undefined Cannot report as itself. |
| 400020 | InvalidEntityType | Entity type "PARAM1" for entity "PARAM2" do not exist |
| 404001 | ObjectNotFound | Requested object id not found in database. See logs for details |
| 404002 | ResourceNotFound | Resource [PARAM1:PARAM2] not found |
| 405000 | MethodNotAllowed |  |
| 409001 | OrderLockedByAnotherUser |  |
| 409002 | BadTableActivity | Table/s already has an order on it |
| 409003 | NoCancellationOnOrderedItem |  |
| 409004 | InvalidToken | Reset/set password token expired or invalid |
| 409005 | WrongPassword |  |
| 409006 | UserEmailAlreadyExist |  |
| 409007 | PaymentAlreadyProcessed | payment already processed |
| 409008 | PaymentProviderInUse | Payment provider PARAM1 in use. Attached to: PARAM2 |
| 409009 | EmailNotFound |  |
| 409010 | CouldNotAcquireResourceLock | Two or more calls try to change the same object at the same time |
| 409011 | OrderHasUnassignedOrderedOffer | order has unassigned ordered offer |
| 409012 | OverTenderNotAllowed | over tender not allowed |
| 409013 | OrderNotBalanced | Order not balanced |
| 409014 | PaymentNotCashed | payment has not been cashed |
| 409015 | CannotAdvanceBusinessDay |  |
| 409016 | SoapTimedOut | Soap Timeout for "PARAM1" |
| 409017 | BadOrderOperation | Cannot delete order due to fired items or payment |
| 409018 | TargetPromotionExists |  |
| 409019 | OrderCannotBeTaken | order cannot be taken |
| 409020 | CreditPaymentPendingConfirmation | credit payment pending confirmation |
| 409021 | NoPaymentsTipsOrRefunds | No payment, tip or refund was applied to the order |
| 409022 | DinerAlreadyHasMember |  |
| 409023 | PaymentFailed | [PARAM2::PARAM3]PARAM1 |
| 409024 | RefundFailed | PARAM1 |
| 409025 | OrderIsDirty | Return, Refund, Discount, OTH etc... was executed on order, with not order-update following it |
| 409026 | PaymentDepositFailed | PARAM1 |
| 409028 | OrderPaymentDocumentsNotIssued | PARAM1 Order Payment Documents Not Issued |
| 409029 | EntityNotFound | Entity (PARAM2) with ID PARAM1 was not found |
| 409030 | PasswordIsTooShort | Password length is less the 6 characters long |
| 409031 | PaymentQuotaExceeded | Cibus payment quota exceeded |
| 409032 | OrderIsNotTaken |  |
| 409033 | OrderLockVersionError |  |
| 409034 | UserAlreadyInOrganization |  |
| 409035 | UserAlreadyHasInvitation |  |
| 409036 | AnotherPaymentInProcess | Another payment in process. |
| 409037 | PaymentWithZeroAmount | payment with 0 amount |
| 409038 | InvalidCourseAction | PARAM1 |
| 409039 | CourseHasIncompleteItem | PARAM1 |
| 409040 | ItemInventoryOutOfStock | PARAM1 |
| 409041 | TipAllReadyExists |  |
| 409042 | PARAM1 | PARAM2 |
| 409043 | UserNotLinkedToCashDrawer |  |
| 409044 | UserAlreadyLinkedToAnotherCashDrawer |  |
| 409045 | CashDrawerAlreadyLinkedToAnotherUser | Cash drawer cannot be linked because it is already linked to another user |
| 409046 | NonVirtualCashDrawer | Cannot link user to a non-virtual cash drawer |
| 409047 | CustomerDetailsRequiredOnPayment | Customer ID / Bn and name are required on payments over 5,000 NIS |
| 409048 | CannotTransferToNonPhysicalDrawer | Funds cannot be transferred to non-physical drawers |
| 409049 | VirtualCashDrawerNotEmpty | Cannot unlink user from a virtual cash drawer PARAM1 when that cash drawer contains money |
| 409050 | UserLinkedToCashDrawer | Cannot clock out user that is linked to a cash drawer |
| 409051 | OrderIsNotFullyPaid | Order is not fully paid. |
| 409052 | NotAllCoursesFired | Some courses was not sent to the kitchen |
| 409053 | NoBusinessDay | Org PARAM1 has not been initialized with a business day! |
| 409054 | TaxNotDefined | Organization ORG_ID has no tax defined for date 2018-11-11T08:54:22.004Z |
| 409055 | CannotDeleteMenuEntity |  |
| 409056 | HasUnresolvedPendingApprovals |  |
| 409057 | UserNotMemberOfOrganization | User [PARAM1] is not a member of organization [PARAM2] |
| 409058 | PendingPaymentsExists |  |
| 409059 | InvalidCardData |  |
| 409060 | InvalidUOM | Invalid Unit Of Measure: PARAM1 |
| 409061 | NoTlogsFound | PARAM1 |
| 409062 | InvalidPrintMessageStatus | Invalid Print Message Status: PARAM1 |
| 409063 | DuplicateDiscount | Duplicate Discount id: PARAM1 |
| 409064 | DuplicateMember | Duplicate Memner id: PARAM1 |
| 409065 | MemberNotSet | Member not set for diner in chair #PARAM1 |
| 409066 | NoValidPromotionFound | No valid promotion found for redeem-code or asset |
| 409067 | OpenedOrdersExists | Some of the orders are still opened |
| 409068 | PaymentCancellationFailed | Payment Cancellation failed [PARAM2::PARAM3]: PARAM1 |
| 409069 | MediaActionFailed | Media Activity Failed [PARAM2::PARAM3]: PARAM1 |
| 409070 | InvalidPayment | Invalid Payment Type: PARAM1 |
| 409071 | PaymentProviderNotFound | Payment Provider not Found for account "PARAM1" (PARAM2) |
| 409072 | CashbackRestricted | Invalid cash-back in request: PARAM1. |
| 409073 | PaymentTimedOut | Payment timed out. |
| 409074 | TenderProhibitedOnChargeAccounts | tender PARAM1 cannot be used to pay for charge accounts |
| 409075 | MissingProviderConfiguration | provider "PARAM1" is missing configuration for "PARAM2" |
| 409076 | UserCodeIsNotDefined | User code is not defined. PARAM1 |
| 409077 | ClockByScheduleFailed | clock PARAM1 Action Failed "[PARAM2::PARAM3] |
| 409078 | AttendanceManipulationForbidden | Cannot Update Attendance information scheduled by "PARAM1". |
| 409079 | ScheduleManagementSystemOffline | Failed to execute "PARAM1" Schedule Management System. It might be offline. |
| 409080 | NotAuthorizedToDeleteUser | Not authorized to delete user |
| 409081 | LoyaltyCardNotDefined | No Loyalty Club is defined for "PARAM1" in organization [PARAM2] |
| 409082 | DenormalizationInProcessError | A sales denormalization is currently running. Try again later. |
| 409083 | DenormalizationAbortedError | Sales denormalization was aborted. |
| 409084 | AssignmentDontMatchProfile | Assignment profile don't match user's profile |
| 409085 | SpecificAssignmentDontMatchAssignmentProfile | Specific assignment don't match assignment profile |
| 409086 | ActionProhibitedOnLiveOrganization | Organization is live, can not delete all items |
| 409087 | CyclicModifierGroupDefinition | Item ID PARAM1 in modifier group PARAM2 ("PARAM3") is a cyclic reference. |
| 409088 | NotAuthorizedToReactivateUser | Not authorized to reactivate user |
| 409089 | MultipleInvoicesProhibitedForWalkIn |  |
| 409090 | IllegalInvoiceAmount |  |
| 409091 | ProcessOnlineOrderFailed | Failed to process online order. See log for details |
| 409092 | PayForOnlineOrderFailed | Failed to pay for online order. See log for details |
| 409093 | PaymentProviderTimeout | Payment provider did not respond within the configured time limits. |
| 409094 | MultipleDeliveryNotesProhibitedForWalkIn |  |
| 409095 | SurveyManagementSystemOffline | Failed to execute "PARAM1" Survey Management System. It might be offline. |
| 409096 | SendSurveyFailed | send survey  Failed"[PARAM1::PARAM2] |
| 409097 | SendReservationFailed | Send Reservation Failed"[PARAM1::PARAM2] |
| 409098 | PaymentServiceUnavailable | "PARAM1" payment service is not available |
| 409099 | UnAuthorizedPaymentsExists | There are Un-Authorized Payments in the Order. Please authorize the payments and issue the relevant documents |
| 409100 | OrderLockedOnAnotherDevice |  |
| 409101 | InvalidCouponCode | invalid coupon code |
| 409102 | InvalidDeviceSetting | Invalid Parameter: PARAM1 |
| 409103 | ImportForOneOrMoreOrdersFailed | Import for one or more orders failed |
| 409104 | ImportForOrderWithSameIdAlreadyPending | Another import for order [PARAM1] is pending. Please retry |
| 409105 | OrderWasAlreadyClosed | Order [PARAM1] already closed |
| 409106 | ImportedOrderVersionMismatch | Newer version of Order [PARAM1] found in server |
| 409107 | ImportedOrderPaymentMismatch | Offline payments on [PARAM1] exists both on server and import data |
| 409108 | NewerOrderAlreadyImported | Newer Order [PARAM1] already imported |
| 409109 | OlderOrderWasImported | Older Order was imported for [PARAM1] |
| 409110 | SendSmsMessageFailed | Failed to send SMS to "PARAM1". Error: undefined |
| 409111 | ClosedOrderImportedAsOpened | Order [PARAM1] imported as closed, although it was previously imported as opened |
| 409112 | InvalidBusinessDateOperation | Cannot set business date to [PARAM1]. Reason (PARAM4): PARAM2.(current date: [PARAM3]) |
| 409113 | ImportedPaymentFailed | Offline payment on [PARAM1] failed during import |
| 409114 | AlreadyHaveDefaultOffer | Item PARAM1 already have default offer |
| 409115 | ItemGroupIsConnectedToOffer | Item group is connected to offer undefined |
| 409116 | MustEnterAtLeastOneProfile | Must enter at least one profile when menu view visibility is byProfile |
| 409117 | PaymentAlreadyRefunded | Payment with ID PARAM1 has already been refunded. |
| 409118 | InvalidRefund | PARAM1 |
| 409119 | MustEnterAtLeastOneTimeSlot | Must enter at least one time slot when menu view visibility is byTimeSlot |
| 409120 | ShareLimitForOrderExceeded | Share by PARAM1 limit exceeded |
| 409121 | PayForOnlineOrderCancelled | Online payment canceled |
| 409122 | InvalidOrganizationParam | Organization "PARAM1" is not valid as parameter in current authentication context |
| 409123 | InconsistentTaxRateInclusions | Tax rule undefined contains rates with different inclusions |
| 409124 | TaxRateAssociatedToRule | Tax rate PARAM1 cannot be deleted because it is associated to tax rule undefined |
| 409125 | ItemAlreadyAssociatedToTaxRule | Tax rule undefined conflicts with rules "PARAM3" over items "PARAM2" |
| 409126 | TaxRuleAssociationRequired | item PARAM1 must be associated to a tax rule |
| 409127 | TaxRuleContainsItems | Tax rule PARAM1 cannot be deleted because it contains items. |
| 409128 | CannotModifyActiveTaxRate | Active rates in tax rate definition PARAM1 cannot be modified |
| 409129 | InvalidOpenPriceOffer | Offer PARAM1 is not valid for open-price configuration: PARAM2 |
| 409130 | InvalidOpenPriceItem | Item PARAM1 is not valid for open-price configuration: PARAM3 |
| 409131 | BusinessProcessIsNotSatisfied | Business Process [PARAM1] have unsatisfied payments |
| 409132 | BusinessProcessIsClosed | Business Process [PARAM1] is closed |
| 409133 | BusinessProcessInProgress | Business Process [PARAM1] is in progress |
| 409134 | BusinessProcessWasNotOpened | Business Process [PARAM1] was not opened yet. Must close the initiating order. |
| 409135 | BusinessDayHasUnsettledOrders | Cannot execute end of day: Business day has unsettled orders. Settle the orders and try again. |
| 409136 | CannotCloseCurrentBusinessDay | Cannot close business day 2018-11-11T08:54:22.004Z because it is the current active day(Current time: 2018-11-11T08:54:22.031Z). Advance it instead. |
| 409137 | CannotMoveOrderToClosedDay | Order cannot be moved to business date 2018-11-11T08:54:22.004Z because it is closed. |
| 409138 | ProviderSoapError | Unexpected Soap Error [PARAM3] from service provider: "PARAM1" |
| 409139 | ImportedOrderCannotBeClosed | Order [PARAM1] was imported, but could not be closed |
| 409140 | EmployeeAssignmentLinkedToUser | Employee assignment is linked to users |
| 409141 | PrintTemplateLinkedToRules | PARAM1 |
| 409149 | PaymentCaptureFailed | PARAM1 |
| 409165 | DepositMoreInformationFailed | PARAM1 |
| 409409 | EntityAlreadyExists | PARAM1 already exists. |
| 409500 | InvalidConfiguration | PARAM1 |
| 409700 | InvalidPaymentData | PARAM2:PARAM1 |
| 409801 | CreditCardBlocked | credit card blocked |
| 409802 | CreditCardStolen | credit card stolen |
| 409803 | CreditCardCallCompany | call credit card company |
| 409804 | CreditCardRefusal | credit card refusal |
| 409805 | CreditCardForged | credit card forged |
| 409806 | CreditCardNotSupported | credit card not supported |
| 409807 | CreditCardNotOK | credit card not ok |
| 409808 | CreditCardExpired | credit card expired |
| 409809 | CreditCardCheckDigit | credit card check digit |
| 409810 | CreditCardCVVError | cvv error |
| 409811 | CreditCardMagneticStripeTooShort | credit card magnetic stripe is too short |
| 409901 | LoyaltyCustomerNotFound | member with identifier PARAM1 not found |
| 409902 | KeeprzRedeemCodeNotFound | redeem code not found |
| 409903 | LoyaltyGenericError | Loyalty provider PARAM1 returned error: "PARAM2" |
| 409904 | LoyaltyInsufficientCredits | PARAM1 member points redemption refused. Requested credits: PARAM2, available credits: PARAM3 |
| 409905 | LoyaltyBenefitsNotSynced | Loyalty member benefits need to be synced. |
| 409940 | LoyaltyTransactionCommitted | Operation prohibited in current order. Transaction already committed vis-a-vis current member's loyalty provider. |
| 500001 | OrganizationMissing | Organization Missing |
| 500002 | ConfigurationMissing | PARAM1 configuration is  missing in config file |
| 500100 | KeeprzGenericError |  |
| 500300 | DatabaseError | DbError: PARAM1 |


