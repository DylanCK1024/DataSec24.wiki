**AWS Indetity and Access Management (IAM)**

Sections

1. IAM fundamentals
2. Authenticating with IAM

**AWS Identity and Access Management (IAM)**

1. Securely shares and controls individual and group access to you AWS resoruces
2. Integrates with many others AWS services
3. Supports federated identity management
4. Supports granular permissions
5. Supports multi-factor authentication (MFA)
6. Provides identity information for inssurance

---

**IAM Overview**

- User
    
    A person or application that can authenticate with an AWS User
    

- Group
    
    A collection of IAM users who are granted identical authorization
    

- Role
    
    An identity uded to grant a temporary set of permission to make AWS service request
    

- IAM policy
    
    The document that defines which resources can be accessed and the leve of access to each resource.
    

---

**Terminology IAM**

- IAM entity: Used by AWS for authentication (users and roles).

- IAM identity: Used to identify and group.

- IAM resource: The user, group, role, policy, and identity provider objects that are stores in IAM

- Principal: A person or application that uses the AWS account root user, IAM user, or IAM role to sign in and make request to AWS.

---

Service endpoints

1. To connect to an AWS service, you must use the URL of the entry point for that service, known as an endpoint.
2. The AWS software development kits (SDKs) and AWS CLI use the default endpoint for each service in an AWS Region.
3. You can specify alternate endpoints for API requests based on configuration requirements.

---

Multi-factor authetication (MFA)

### Adds an extra layer of pretection on top of your user name and password

- Users prompted for an authetication code
- Can be hardware based or a virtual device

### Activate MFA for:

- AWS Management Console users
- AWS API users (require temporary security credentials)

### Examples of MFA devices:

- Security Keys (YuniKey, Gemalto)
- Applications (Google Authenticator, Authy)
- Hardware devices

---

## AWS Single Sign-On (AWS SSO)

- Create or connect identities once and manafe acces centrally across your AWS account.
- AWS SSO provides a unified administration experience to define, custumize, and assign fine-grained access.
- Users are provided a user portal to access all their assigned AWS accounts or cloud applications.
- You can flexibly configure acces to run parallel to or replace AWS account acces management by using IAM.

## AWS Directory Service

- AWS Directory Service for Microsoft Active Directory, also called AWS managed Microsoft AD.
- Facilities directory-aware workloads and AWS resorces to use managed Active Directory in the AWS Cloud.
- Provides the ability to extend your existing Active Directory ti AWS by using your existing on-premises user credentials to access cloud resources.
- Supports Active  Directory SSO to AWS application by using a single set of credentials.

## Amazon Cognito

- Integrates user sign-up, sign in, and access control with web and mobile application.
- Provides a secure identify store that can also scale to millions of users with Amazon Cognito user pools.
- Offers user sign-in through enterprise identity providers and social identity providers such as Apple, Google and Amazon.
- Provides the ability to create unique identities for your users and federate them with identity providers through Amazon Cognito identity pools.