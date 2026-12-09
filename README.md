# EXPERIMENT 5: AUDITING CLOUD ACTIVITY USING AWS CLOUDTRAIL

# DEVELOPED BY: SAMYUKTHA S
# REGISTER NUMBER: 212225040363

## 1. Objective

To audit and monitor cloud activity in AWS using AWS CloudTrail by viewing and analyzing recorded AWS events and identifying important audit information such as user identity, event name, event time, AWS service, region, and operation status.

## 2. Requirements

- AWS Account
- Web Browser
- Internet Connection
- Amazon S3 Access
- AWS CloudTrail

## 3. Introduction

AWS CloudTrail is a monitoring and auditing service that records activities performed in an AWS account.

It helps identify:
- Who performed an activity.
- What operation was performed.
- When the activity occurred.
- Which AWS service was involved.
- The AWS Region where the activity occurred.
- Whether the operation generated an error.

CloudTrail Event History provides a view of recent management events for auditing and monitoring purposes.

## 4. Implementation Procedure

### PART A – ACCESS AWS CLOUDTRAIL

**Step 1: Login to AWS**

1. Open the AWS Management Console.
2. Sign in using your AWS account.
3. Search for CloudTrail in the AWS search bar.
4. Select AWS CloudTrail.
5. Open the CloudTrail Dashboard.

**AWS CloudTrail Dashboard**

<img width="1920" height="1080" alt="Screenshot (251)" src="https://github.com/user-attachments/assets/57aa451e-c605-4be2-af45-a75ce4c35d6a" />


### Step 2: Open Event History

1. In the CloudTrail navigation menu, select Event History.
2. View the recent AWS management events.
3. Examine the available event details.
4. Review the recorded AWS activities.

The Event History page displays:
- Event Name
- Event Time
- User Name
- Event Source
- Resource Type
- Resource Name

**CloudTrail Event History**

<img width="1920" height="1080" alt="Screenshot (252)" src="https://github.com/user-attachments/assets/0db2c858-9849-4b27-921c-7c4409bd10b0" />


---

### PART B – ANALYZE A CLOUDTRAIL EVENT

### Step 3: Select CreateBucket Event

1. From Event History, select the CreateBucket event.
2. Open the event details.
3. Examine the event information.
4. Identify the user, event source, AWS Region, and operation status.

### Step 4: Analyze the CreateBucket Event

The CreateBucket event indicates that an Amazon S3 bucket creation operation occurred.

**Observation Table 1: CreateBucket Event**

| Parameter | Observation |
|---|---|
| Event Time | October 31, 2026, 10:26:22 (UTC+05:30) |
| User Name | root |
| Event Name | CreateBucket |
| Event Source | s3.amazonaws.com |
| AWS Region | ap-south-1 (Mumbai) |
| Read-only | false |
| Error Code | - (No error code reported) |
| Activity | S3 bucket creation |
| Resource Type | AWS::S3::Bucket |
| Resource Name | samyuktha-cloud-storage-001 |
| Result | No error code reported |

**CreateBucket Event Details**
<img width="1920" height="1080" alt="Screenshot (253)" src="https://github.com/user-attachments/assets/6d245bda-428f-45d6-9937-2f6f6ddb346d" />


---

### PART C – IDENTIFY ANOTHER CLOUDTRAIL EVENT

### Step 5: Select Another Event

1. Return to CloudTrail → Event History.
2. Select another available event.
3. Open its details.
4. Examine the event information.

The event selected for this experiment is AutomatedDefaultVpcCreation.

This event is associated with Amazon EC2.

### Step 6: Analyze the Second Event

**Observation Table 2: AutomatedDefaultVpcCreation Event**

| Parameter | Observation |
|---|---|
| Event Time | October 31, 2026, 10:30:49 (UTC+05:30) |
| User Name | - (Not displayed) |
| Event Name | AutomatedDefaultVpcCreation |
| Event Source | ec2.amazonaws.com |
| AWS Region | ap-south-1 (Mumbai) |
| Read-only | false |
| Error Code | - (No error code reported) |
| Activity | Automated default VPC creation |
| Resource Type | No resources referenced |
| Result | No error code reported |

**AutomatedDefaultVpcCreation Event Details**

<img width="1920" height="1080" alt="Screenshot (254)" src="https://github.com/user-attachments/assets/7aa46cb3-67b2-4b34-9148-595fb7193c01" />


---

### PART D – COMPARE THE EVENTS

### Step 7: Prepare the Audit Comparison

The two CloudTrail events are compared based on their event time, user identity, event name, event source, AWS Region, read-only status, and result.

**Observation Table 3: Event Comparison**

| Parameter | Event 1 | Event 2 |
|---|---|---|
| Event Time | October 31, 2026, 10:26:22 | October 31, 2026, 10:30:49 |
| User Name | root | - |
| Event Name | CreateBucket | AutomatedDefaultVpcCreation |
| Event Source | s3.amazonaws.com | ec2.amazonaws.com |
| AWS Region | ap-south-1 | ap-south-1 |
| Read-only | false | false |
| Error Code | - | - |
| Activity | S3 bucket creation | Automated VPC creation |
| Result | No error code reported | No error code reported |

---

## 5. SECURITY AUDIT ANALYSIS

### Step 8: Identify Who, What, When and Where

**Event 1 – CreateBucket**

- **WHO:** root user.
- **WHAT:** CreateBucket operation was performed to create an Amazon S3 bucket.
- **WHEN:** October 31, 2026, at 10:26:22 (UTC+05:30).
- **WHERE:** ap-south-1 (Mumbai).
- **RESULT:** No error code was reported.

**Event 2 – AutomatedDefaultVpcCreation**

- **WHO:** User name was not displayed in the event details.
- **WHAT:** Automated default VPC creation.
- **WHEN:** October 31, 2026, at 10:30:49 (UTC+05:30).
- **WHERE:** ap-south-1 (Mumbai).
- **RESULT:** No error code was reported.

### Step 9: Final Audit Table

| Event Time | User | Event Name | Service | Region | Read-only | Result | Activity |
|---|---|---|---|---|---|---|---|
| Oct 31, 2026, 10:26:22 | root | CreateBucket | Amazon S3 | ap-south-1 | false | No error | S3 bucket creation |
| Oct 31, 2026, 10:30:49 | - | AutomatedDefaultVpcCreation | Amazon EC2 | ap-south-1 | false | No error | Automated VPC creation |

---

## 6. Meaning of Important CloudTrail Fields

| Field | Meaning |
|---|---|
| Event Time | Time at which the activity occurred. |
| User Name | User or identity associated with the activity. |
| Event Name | AWS operation that was performed. |
| Event Source | AWS service that generated the event. |
| AWS Region | Region where the activity occurred. |
| Read-only | Indicates whether the event was only a read operation or involved a change. |
| Error Code | Indicates whether an error occurred. |

---

## 7. Results and Observations

1. AWS CloudTrail was accessed successfully through the AWS Management Console.
2. Event History was used to view recorded AWS management events.
3. The CreateBucket event was analyzed to identify an Amazon S3 bucket creation operation.
4. The AutomatedDefaultVpcCreation event was analyzed to identify an Amazon EC2-related activity.
5. Both events were recorded in the ap-south-1 (Mumbai) Region.
6. Both events displayed read-only as false.
7. No error code was reported for either event.
8. The two events were compared using their audit information.

## 8. Conclusion

The cloud activities in AWS were successfully audited using AWS CloudTrail Event History. Different AWS events were examined based on event time, user identity, event name, event source, AWS Region, read-only status, and error status.

The experiment demonstrated how AWS CloudTrail provides an audit trail for monitoring, accountability, and investigation of cloud activities.
