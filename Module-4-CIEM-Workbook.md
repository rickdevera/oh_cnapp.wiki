

# Tenable Cloud Security Lab Workbook 

## Introduction



### Test Environment

- **Cloud Provider(s):** AWS  

**Note**:  *Tenable Cloud Security is a mulit-cloud solutions for AWS, GCP, and Microsoft Azure*
- **Tenable Cloud Security**
- **Lab Platform:** AWSJams

### Prerequisites

- Unique login to Tenable Cloud Security platform with [view, collaborator, administrator] log in permissions.
- AWS account.
- Pre-defined compliance standards and policies.

### Use Case

#### Customer Scenario

A multinational corporation operates a complex cloud infrastructure across multiple cloud platforms (AWS, Azure, and GCP). The company's IT security team struggles with the following:

1.  Understanding effective permissions across various accounts and federated identities.
1.  Identifying and addressing misconfigured identities, third-party access, and excessive permissions.
1.  Implementing a strategy for least privilege and automatic remediation.
1.  To address these challenges, the company evaluates a Cloud Identity and Entitlements Management (CIEM) solution to improve visibility, governance, and least-privilege practices. The following is a use case scenario focusing on AWS, meeting the specified requirements.

#### Customer Need

1.  The customer is concerned about the following:

    1.  Unauthorized access to AWS resources due to unclear or misconfigured permissions.
    1.  Risk arising from excessive permissions granted to identities.
    1.  Time-consuming manual processes for identifying and correcting misconfigurations.

1.  To meet these needs, the customer seeks a CIEM solution to:
    1.  Gain detailed visibility into effective permissions, ensuring that identity management and access policies are aligned with security best practices.
    1.   Implement risk-based identity governance to highlight critical security issues and automate least-privilege remediation.

### Requirements and CIEM Features

1. **Effective Permissions**
   - **Visibility into Effective Permissions in AWS:** The CIEM solution must provide insights into permissions granted by IAM policies, conditions, resource policies, permission boundaries (PB), and service control policies (SCPs).
   - **Visualization and Analysis:** The solution should enable visualizing effective permissions from identity and resource perspectives, with querying capabilities for deeper analysis.
   
1. **Identity Governance**
   - **Risk-based Visibility into Identities:** The CIEM solution must prioritize identities based on risk, highlighting those with excessive permissions or that are otherwise misconfigured (e.g., inactive, static keys, or lacking MFA).
   - **Visibility into 3rd Party Access:** The solution should reveal access by third-party entities to identify potential risks.
   
1. **Least Privilege**
   - **Excessive Permissions Analysis:** The CIEM solution should identify and recommend remediation for identities with excessive permissions, based on cloud activity logs and API analysis.
   - **Least-Privilege Recommendations for AWS:** Generate tailored recommendations for reducing permissions to the least required level.
   
1. **Remediation**
   - **IaC Templates for Remediation:** The CIEM solution should support Terraform and CloudFormation templates to automate remediation.
   - **Automatic Remediation:** The CIEM solution should offer automatic remediation options for identities with excessive access.
____   
### Steps to Demonstrate by customer requirements 

This module is a guide to demonstrate these requirements using Tenable Cloud Security:

#### Demo Effective Permissions

1. **Visibility into Effective Permissions:**
    - Use Tenable Cloud Security to view effective permissions for federated identities and other AWS accounts. Examine IAM policies, SCPs, and resource policies.
    - Visualize effective permissions from identity and resource perspectives to understand the overall permission structure.

    1.  An extensive reference for visibility into permissions can be found *[here](https://docs.ermetic.com/docs/identity-intelligence#identity-column-data)*, the following steps provide some insight over how to demo effective permissions.  

        1.  `Click` on the **IAM** menu item from the left-menu
        1.  `Select` **Identity Intelligence**
        1.  `Mouse-over` each of the icons under the **Permission Category Column** <sup>[Reference](https://docs.ermetic.com/docs/permission-analysis-and-risk-levels)</sup>
            - this will provide with a mapping of identity activity categories, and a color-coded risk severity level.
        1.  `Click` on the number under **Findings**, this will provide the number of findings associated with the identity. Click on the number to view a searchable list of the findings.
        1.  On the far right of each row, `Click` on the **vertical ellipse** to view more information about the identity (ie.  Generate least privileged policies)

    1.  Validation Question:
        1.  What Activity Categories are mapped to the role named **ohcnapp-base-stack-OHcnappEC2PrivilegedEscalation**?

1. **Identity Governance and Risk Analysis:**
   - Analyze identity configurations to identify misconfigurations (e.g. inactive accounts, static keys, lack of MFA).
   - Tenable Cloud security provides many ways to display risk-based visibility to prioritize identities that require immediate attention.

    1.  Finding lack of MFA use
        1.  `Click` on **Inventory**, from the left menu
        1.  `Select` **IAM Users**
        1.  Note the **MFA** column

    1.  Find inactive accounts
        1.  `Click` on **IAM->Dashboard** from the left menu
        1.  Note the graph for inactive accounts for both user accounts  and service accounts.
        1.  Validation Question
            1.  How many inactive user accounts were found?

    1.  Immediate action based on severity level.
        1.  `Click` on **Findings** from the left menu
        1.  `Filter` on the **IAM** Category and **Critical** and **High** Severity level
        1.  Validation Question
            1.  How many critical severity policy violations were found?  How many high severity policy violation were found?



1. **Visibility into 3rd Party Access**: Monitoring and managing third-party access to CloudTech’s cloud environments is crucial for preventing unauthorized access.

    1.  `Click` on **Inventory**
    1.  `Click` on **IAM->IAM Roles**
    1.  `Click` the **3rd Party** filter to view cross account access.

1. **Visibility into Misconfigured Identities**: Identifying identities with potential risks, such as inactivity, use of static keys, or lack of MFA, is vital for maintaining security hygiene.
    1.  From the left-menu, `Click` on **IAM->Identity Intelligence**
    1.  `Select` **Labels**
    1.  `Select` **No MFA**
    1.  `View` the results of all IAM users/roles that have no MFA's configured.  This does not follow best practices.
    1.  `Click` on the **Resource** Name
    1.  `Click` on the **Credentials** menu tab
    1.  `View` output for more details.


##### Least Privileged Access

1. Analyze permissions to identify excessive access rights. 

    1.  From the left menu, `Select`  **IAM->Excessive* Permissions**
    1.  `Click` on the icon for **Overprivileged** service identities.
    1.  `Click` on the resources to drill down to the details.

    1.  Validation question
        1.  What is the names of the Overprivileged Users? 

      
##### Remediation

1. **Recommendations and Remediation**: 

    1.  Generate least-privilege recommendations for all integrated cloud environments. 

        1.  `Verify` that *only* the **ambassador-ro** account is selected
        1.  `Click` on **IAM->Excessive Permissions** from the left manu.
        1.  `Click` on the icon for **Overprivileged** user identities
        1.  `Search` on the a users name (ie OHcnappUser001)
        1.  `Click` on the **vertical ellipse** on the top right of the dashboard.
        1.  `Select` **Generate Least Privilege policy**
        1.  `Select` the time since created.
        1.  `View` the new policy that was generated.
      
    1.  Validation question
        - Provide reasons where you would want to exclude IAM resources from the Findings results.


    1.  Utilize Tenable Cloud Security’s IaC templates for quick remediation and implement automatic remediation for identities with excessive access.
        1.  `Click` on **IAC** from the left menu
        1.  `Click` on the *failed** scan
        1.  `Click` on in the row were IaC misconfigurations were found.
        1.  `Review` the policy that was created.



##### Alerting and Continuous Monitoring

1.  Set up continuous monitoring and alerts for any changes in permissions or new risks identified. Regularly review and update permissions in line with Tenable Cloud Security’s recommendations to ensure ongoing compliance with best practices.

    1.  `Click` on **Compliance** on the left-menu
    1.  `Review` and `Interpret` the *ratings* for each compliance reports found.

    1.  Validation question
        1.  Which compliance reports give a score 70% and above.

[Home](Home)