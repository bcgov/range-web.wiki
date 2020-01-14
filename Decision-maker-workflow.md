# Relevant issues:

[#259](https://github.com/bcgov/range-web/issues/259)

# Images

![Decision maker workflow diagram](https://camo.githubusercontent.com/15efa6426b8741edd282c10df1af07b66b32ec76/68747470733a2f2f696d616765732e7a656e68756275736572636f6e74656e742e636f6d2f3564393337313631633865346438303030313232373838312f61643533663238312d383232362d343232362d613232632d663066376432313333633561)

# Background information

Message from Lisa on slack (Jan 8 2020):  
  > Staff are going to need to provide fairly lengthy rationales and attach documents to their recommendations to staff (ex. consultation or referral summaries) as not all needed material is available via hyperlink
Decision makers are the people who must make the final decision if an RUP is to be approved. Typically the decision maker will be the district manager. 

- Decision makers may want to delegate other people to act as the decision maker.

- Decision makers make decisions on plans that are marked as "awaiting decision" by range officers.

- Can not edit the plan.

- There is an approval checklist that the DM must go through.

- Options a DM can choose: 

  - Approve
  - Approve with Conditions
    - If chosen, they must select which conditions to include
  - Not Approved - Further Work Required
  - Not Approved

DMs are assigned to a district, and a district has only one decision maker at a time. The RANs a DM is responsible for is based on this district (districts have zones, and agreements are associated with a zone). Decision makers can be assigned to more than one district at a time.

DMs view all RUPs for their district on the plan list page, not just the ones awaiting decision.

## Recommendation package

There is also some info that Range officers will have to compile before sending an RUP for confirmation (the "recommendation package", [https://github.com/bcgov/range-web/issues/218](https://github.com/bcgov/range-web/issues/218))

Included information:

- Background **(required)**: A few paragraphs of text
- Consultation summary: A few paragraphs of text
- Consultation Record URL **(optional)**
- Consultation record: file attachment **(optional)**
- Stakeholder summary **(optional)**: A few paragraphs of text
- Stakeholder record URL **(optional)**
- Stakeholder review record: file attachment
- Selectable recommendation:
    - Approve
    - Approve with Conditions
        - If chosen, they must create a list of separate conditions that can be selected by the DM
    - Not Approved - Further Work Required
        - If chosen, they must describe what further work is required in a field.
    - Not Approved

The RO then can submit the recommendation package to the DM for the district.

# Ideas

- Create a new decision maker role
- This role will only be able to approved or reject RUPs
- Should only need access to statuses 15 and 16 (and disallow range officers from making a decision)