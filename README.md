# EXPERIMENT 4 - AUDITING CLOUD ACTIVITY USING AWS CLOUDTRAIL
# Name: DEVI S
# Rwgister no: 212225100008

## OBJECTIVE

To audit and monitor cloud activity in AWS using AWS CloudTrail by viewing and analyzing recorded AWS events and identifying important audit information such as user identity, event name, event time, AWS service, region, and operation status.

---

## REQUIREMENTS

* AWS Account
* Web Browser
* Internet Connection
* Amazon S3 Access
* AWS CloudTrail

---

# PART A - ACCESS AWS CLOUDTRAIL

## Step 1: Login to AWS

1. Open the AWS Management Console.
2. Sign in using your AWS account.
3. In the AWS search bar, type **CloudTrail**.
4. Select **AWS CloudTrail**.

<img width="1917" height="961" alt="image" src="https://github.com/user-attachments/assets/8dce1e25-4a9a-4eee-b957-54a50e6b0dd7" />


## Step 2: Open Event History

1. In the CloudTrail navigation menu, select **Event history**.
2. CloudTrail displays recent AWS activity.
3. Review the available events.

The Event History page displays information such as:

* Event time
* Username
* Event name
* Event source
* Resource type
* Resource name

<img width="1917" height="911" alt="image" src="https://github.com/user-attachments/assets/2371d10c-d410-4fa3-895a-9436469ee6ec" />


---

# PART B - ANALYZE A CLOUDTRAIL EVENT

## Step 3: Select an Event

From the Event History list, an S3-related event was selected.

The event selected was:

**CreateBucket**

The event details were opened and analyzed.

<img width="1917" height="916" alt="image" src="https://github.com/user-attachments/assets/dd114f63-520f-4d34-bd49-98a19febf284" />




---

## Step 4: Analyze the CreateBucket Event

The **CreateBucket** event indicates that an Amazon S3 bucket creation operation occurred.

| Parameter        | Observation                           |
| ---------------- | ------------------------------------- |
| **Event Time**   | October 31, 2026, 10:02:37 (UTC+05:30) |
| **User Name**    | 54d8f428-d0b1-70a9-5469-6df1f67f89a2                                 |
| **Event Name**   | CreateBucket                          |
| **Event Source** | s3.amazonaws.com                      |
| **AWS Region**   | ap-southeast-2                            |
| **Read-only**    | false                                 |
| **Error Code**   | -                                     |
| **Activity**     | S3 bucket creation                    |

### Meaning of Important Fields

| Field            | Meaning                                                                    |
| ---------------- | -------------------------------------------------------------------------- |
| **Event Time**   | Time at which the activity occurred                                        |
| **User Name**    | User or identity associated with the activity                              |
| **Event Name**   | AWS operation that was performed                                           |
| **Event Source** | AWS service that generated the event                                       |
| **AWS Region**   | Region where the activity occurred                                         |
| **Read-only**    | Indicates whether the event was only a read operation or involved a change |
| **Error Code**   | Indicates whether an error occurred during the operation                   |

---

# PART C - IDENTIFY ANOTHER CLOUDTRAIL EVENT

## Step 5: Select Another Event

1. Return to **CloudTrail → Event history**.
2. Select another event.
3. Open its details.
4. Record the important fields.

The second event selected was:

**AutomatedDefaultVpcCreation**

This event is associated with **Amazon EC2** and represents automated creation of the default VPC infrastructure.

<img width="1917" height="912" alt="image" src="https://github.com/user-attachments/assets/fe3c08a1-f4b5-49b3-b93d-3d6936fc57f4" />



---

## Step 6: Analyze the Second Event

| Parameter        | Observation                           |
| ---------------- | ------------------------------------- |
| **Event Time**   | October 15, 2026, 09:14:29 (UTC+05:30) |
| **User Name**    | -                                     |
| **Event Name**   | AutomatedDefaultVpcCreation           |
| **Event Source** | ec2.amazonaws.com                     |
| **AWS Region**   | ap-southeast-2                            |
| **Read-only**    | false                                 |
| **Error Code**   | -                                     |
| **Activity**     | Automated Default VPC creation        |

---

# PART D - COMPARE THE EVENTS

## Step 7: Prepare the Audit Comparison

The two CloudTrail events were compared as follows:

| Parameter        | Event 1                   | Event 2                        |
| ---------------- | ------------------------- | ------------------------------ |
| **Event Time**   | October 31, 2026, 10:02:37 (UTC+05:30) | October 15, 2026, 09:14:29 (UTC+05:30)      |
| **User Name**    | 54d8f428-d0b1-70a9-5469-6df1f67f89a2                    | -                              |
| **Event Name**   | CreateBucket              | AutomatedDefaultVpcCreation    |
| **Event Source** | s3.amazonaws.com          | ec2.amazonaws.com              |
| **AWS Region**   | ap-southeast-2                | ap-southeast-2                     |
| **Read-only**    | false                     | false                          |
| **Error Code**   | -                         | -                              |
| **Activity**     | S3 bucket creation        | Automated Default VPC creation |

---

# PART E - SECURITY AUDIT ANALYSIS

## Step 8: Identify Who, What, When and Where

### Event 1 — CreateBucket

| Question    | Answer                            |
| ----------- | --------------------------------- |
| **WHO?**    | 54d8f428-d0b1-70a9-5469-6df1f67f89a2                              |
| **WHAT?**   | CreateBucket — S3 bucket creation |
| **WHEN?**   | October 31, 2026, 10:02:37 (UTC+05:30)         |
| **WHERE?**  | ap-southeast-2                        |
| **RESULT?** | Successful — No error code        |

### Event 2 — AutomatedDefaultVpcCreation

| Question    | Answer                                                       |
| ----------- | ------------------------------------------------------------ |
| **WHO?**    | - (AWS automated service activity)                           |
| **WHAT?**   | AutomatedDefaultVpcCreation — Automated Default VPC creation |
| **WHEN?**   | October 15, 2026, 09:14:29 (UTC+05:30)                                    |
| **WHERE?**  | ap-southeast-2                                                   |
| **RESULT?** | Successful — No error code                                   |

---

# Step 9: Final Audit Table

| Parameter      | Event 1                   | Event 2                        |
| -------------- | ------------------------- | ------------------------------ |
| **Event Time** | October 31, 2026, 10:02:37 (UTC+05:30) | October 15, 2026, 09:14:29 (UTC+05:30)     |
| **User**       | 54d8f428-d0b1-70a9-5469-6df1f67f89a2                       | -                              |
| **Event Name** | CreateBucket              | AutomatedDefaultVpcCreation    |
| **Service**    | Amazon S3                 | Amazon EC2                     |
| **Region**     | ap-southeast-2                | ap-southeast-2                    |
| **Read-only**  | false                     | false                          |
| **Result**     | Successful                | Successful                     |
| **Activity**   | S3 bucket creation        | Automated Default VPC creation |

---

# RESULT

The cloud activities in AWS were successfully audited using **AWS CloudTrail Event History**. Two different AWS events, **CreateBucket** and **AutomatedDefaultVpcCreation**, were examined and compared based on event time, user identity, event name, event source, AWS Region, read-only status, and error status.

The experiment demonstrated how **AWS CloudTrail provides an audit trail for monitoring, accountability, security auditing, and investigation of cloud activities**.
