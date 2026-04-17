# AWS AIF-C01 — Important Questions (All Practice Tests)


## 🟠 Amazon Bedrock

**Q: A company wants to use a large language model (LLM) on Amazon Bedrock for sentiment analysis. The company needs the LLM to produce more consistent responses to the same input prompt. Which adjustment to an inference parameter should the company make to meet these requirements?**

- A. Decrease the temperature value.
- B. Increase the temperature value.
- C. Decrease the length of output tokens.
- D. Increase the maximum generation length.

✅ **Answer: A**
> Decreasing the temperature value makes the model's output more deterministic and consistent by reducing randomness in response generation. The other adjustments do not directly ensure consistent responses. A company wants to develop a large language model (LLM) application by using Amazon Bedrock an

**Q: A company is building a chatbot to improve user experience. The company is using a large language model (LLM) from Amazon Bedrock for intent detection. The company wants to use few-shot learning to improve intent detection accuracy. Which additional data does the company need to meet these requirements?**

- A. Pairs of chatbot responses and correct user intents
- B. Pairs of user messages and correct chatbot responses
- C. Pairs of user messages and correct user intents
- D. Pairs of user intents and correct chatbot responses

✅ **Answer: C**
> Few-shot learning involves providing the model with a few examples to help it understand how to perform the task. For intent detection, the company needs pairs of user messages and the correct user intents, which will help the LLM improve its accuracy in detecting user intents. The other options do 

**Q: A company wants to assess the costs that are associated with using a large language model (LLM) to generate inferences. The company wants to use Amazon Bedrock to build generative AI applications. Which factor will drive the inference costs?**

- A. Number of tokens consumed
- B. Temperature value
- C. Amount of data used to train the LLM
- D. Total training time

✅ **Answer: A**
> Inference costs for large language models are typically driven by the number of tokens processed during input and output, as each token incurs computational resources. The other factors (temperature value, training data, and training time) do not directly impact inference costs. A company is using A

**Q: A company has created a custom model by fine-tuning an existing large language model (LLM) from Amazon Bedrock. The company wants to deploy the model to production and use the model to handle a steady rate of requests each minute. Which solution meets these requirements MOST cost-effectively?**

- A. Deploy the model by using an Amazon EC2 compute optimized instance.
- B. Use the model with on-demand throughput on Amazon Bedrock.
- C. Store the model in Amazon S3 and host the model by using AWS Lambda.
- D. Purchase Provisioned Throughput for the model on Amazon Bedrock.

✅ **Answer: D**
> Provisioned Throughput is priced lower per request when you have a predictable, steady volume of calls. By committing to a fixed throughput level, you secure the necessary capacity at a reduced unit cost compared to on-demand, making it the most cost-effective choice for steady-minute usage. Which t

**Q: A company wants to use a large language model (LLM) on Amazon Bedrock for sentiment analysis. The company wants to classify the sentiment of text passages as positive or negative. Which prompt engineering strategy meets these requirements?**

- A. Provide examples of text passages with corresponding positive or negative labels in the prompt followed
- B. Provide a detailed explanation of sentiment analysis and how LLMs work in the prompt.
- C. Provide the new text passage to be classified without any additional context or examples.
- D. Provide the new text passage with a few examples of unrelated tasks, such as text summarization or

✅ **Answer: A**
> Providing examples with labels in the prompt helps the LLM understand the context of sentiment analysis, improving its accuracy in classifying the new text passage as positive or negative. The other options do not effectively guide the LLM for sentiment analysis. A security company is using Amazon B

**Q: A company wants to use large language models (LLMs) with Amazon Bedrock to develop a chat interface for the company's product manuals. The manuals are stored as PDF files.  Which solution meets these requirements MOST cost-effectively?**

- A. Use prompt engineering to add one PDF file as context to the user prompt when the prompt is submitted to Amazon Bedrock.
- B. Use prompt engineering to add all the PDF files as context to the user prompt when the prompt is submitted to Amazon Bedrock.
- C. Use all the PDF documents to fine-tune a model with Amazon Bedrock. Use the fine-tuned model to process user prompts.
- D. Upload PDF documents to an Amazon Bedrock knowledge base. Use the knowledge base to provide context when users submit prompts to Amazon Bedrock

✅ **Answer: D**
> Using an Amazon Bedrock knowledge base allows the model to efficiently access relevant information from the PDF manuals when needed, reducing the cost compared to continuously fine-tuning a model or providing all PDFs as context in each prompt. This approach ensures that only necessary context is pr

**Q: A company wants to develop a large language model (LLM) application by using Amazon Bedrock and customer data that is uploaded to Amazon S3. The company's security policy states that each team can access data for only the team's own customers. Which solution will meet these requirements?**

- A. Create an Amazon Bedrock custom service role for each team that has access to only the team's customer data.
- B. Create a custom service role that has Amazon S3 access. Ask teams to specify the customer name on each Amazon Bedrock request.
- C. Redact personal data in Amazon S3. Update the S3 bucket policy to allow team access to customer data.
- D. Create one Amazon Bedrock role that has full Amazon S3 access. Create IAM roles for each team that have access to only each team's customer folders.

✅ **Answer: A**
> Creating a custom Amazon Bedrock service role for each team with restricted access to only the team's customer data ensures compliance with the security policy, providing the necessary data segregation and access control. The other options do not effectively enforce team-specific access or may pose 

**Q: A company is using few-shot prompting on a base model that is hosted on Amazon Bedrock. The model currently uses 10 examples in the prompt. The model is invoked once daily and is performing well. The company wants to lower the monthly cost. Which solution will meet these requirements?**

- A. Customize the model by using fine-tuning.
- B. Decrease the number of tokens in the prompt.
- C. Increase the number of tokens in the prompt.
- D. Use Provisioned Throughput.

✅ **Answer: B**
> Decreasing the number of tokens in the prompt reduces the amount of data being processed, thereby lowering the cost of using the model. Since the model is performing well, reducing the prompt size is a costeffective way to maintain performance while lowering expenses. The other options either increa

**Q: A company is using Retrieval Augmented Generation (RAG) with Amazon Bedrock and Stable Diffusion to generate product images based on text descriptions. The results are often random and lack specific details. The company wants to increase the specificity of the generated images.     Which solution meets these requirements?**

- A. Increase the number of generation steps.
- B. Use the MASK_IMAGE_BLACK mask source option.
- C. Increase the classifier-free guidance (CFG) scale.
- D. Increase the prompt strength.

✅ **Answer: C**
> In Stable Diffusion, the classifier-free guidance (CFG) scale parameter controls how closely the generated image adheres to the provided text prompt. By increasing the CFG scale, the model places more emphasis on the prompt, leading to images that more accurately reflect the specified details. Howev

**Q: A company wants to improve the accuracy of the responses from a generative AI application. The application uses a foundation model (FM) on Amazon Bedrock. Which solution meets these requirements MOST cost-effectively?**

- A. Fine-tune the FM.
- B. Retrain the FM.
- C. Train a new FM.
- D. Use prompt engineering.

✅ **Answer: D**
> Using prompt engineering is the most cost-effective way to improve the accuracy of responses from a generative AI application without retraining or fine-tuning the foundation model (FM). Prompt engineering involves carefully designing the input prompts to guide the model toward producing better resp

**Q: A company deployed a Retrieval Augmented Generation (RAG) application on Amazon Bedrock that gathers financial news to distribute in daily newsletters. Users have recently reported politically influenced ideas in the newsletters.   Which Amazon Bedrock guardrail can identify and filter this content?**

- A. Word filters
- B. Denied topics
- C. Sensitive information filters
- D. Content filters

✅ **Answer: B**
> The Denied topics guardrail lets you define high-level categories (such as politics) that the model must avoid. Bedrock enforces these rules during generation, filtering out any content related to politically influenced ideas. A financial company is developing a fraud detection system that flags pot

**Q: A bank is fine-tuning a large language model (LLM) on Amazon Bedrock to assist customers with questions about their loans. The bank wants to ensure that the model does not reveal any private customer data. Which solution meets these requirements?**

- A. Use Amazon Bedrock Guardrails.
- B. Remove personally identifiable information (PII) from the customer data before fine-tuning the LLM.
- C. Increase the Top-K parameter of the LLM.
- D. Store customer data in Amazon S3. Encrypt the data before fine-tuning the LLM.

✅ **Answer: B**
> Preprocessing your fine-tuning dataset to strip out names, account numbers, and other PII prevents the model from ever ingesting - or later regurgitating - private customer information. This data sanitization step is the most reliable way to guarantee that sensitive details aren’t embedded into the 

**Q: A company is introducing a new feature for its application. The feature will refine the style of output messages. The company will fine-tune a large language model (LLM) on Amazon Bedrock to implement the feature. Which type of data does the company need to meet these requirements?**

- A. Samples of only input messages
- B. Samples of only output messages
- C. Samples of pairs of input and output messages
- D. Separate samples of input and output messages

✅ **Answer: C**
> Fine-tuning a large language model to refine the style of output messages requires training data consisting of paired input and output messages. These pairs allow the model to learn the relationship between the input provided and the desired styled output, ensuring the fine-tuned model produces resp

**Q: A company wants to create a chatbot by using a foundation model (FM) on Amazon Bedrock. The FM needs to access encrypted data that is stored in an Amazon S3 bucket. The data is encrypted with Amazon S3 managed keys (SSE-S3). The FM encounters a failure when attempting to access the S3 bucket data. Which solution will meet these requirements?**

- A. Ensure that the role that Amazon Bedrock assumes has permission to decrypt data with the correct encryption key.
- B. Set the access permissions for the S3 buckets to allow public access to enable access over the internet.
- C. Use prompt engineering techniques to tell the model to look for information in Amazon S3.
- D. Ensure that the S3 data does not contain sensitive information.

✅ **Answer: A**
> The foundation model needs the appropriate permissions to decrypt the encrypted data in the S3 bucket. Ensuring that the role used by Amazon Bedrock has permission to access and decrypt the data will resolve the access failure. The other options are not suitable for addressing the encryption and per

**Q: A company uses a foundation model (FM) from Amazon Bedrock for an AI search tool. The company wants to fine-tune the model to be more accurate by using the company's data. Which strategy will successfully fine-tune the model?**

- A. Provide labeled data with the prompt field and the completion field.
- B. Prepare the training dataset by creating a .txt file that contains multiple lines in .csv format.
- C. Purchase Provisioned Throughput for Amazon Bedrock.
- D. Train the model on journals and textbooks.

✅ **Answer: A**
> Fine-tuning a foundation model involves training it with labeled data that contains both input prompts and corresponding expected completions to adjust the model’s behavior to fit the company’s needs. The other options are not directly related to the fine-tuning process using specific labeled data. 

**Q: A company wants to build a generative AI application by using Amazon Bedrock and needs to choose a foundation model (FM). The company wants to know how much information can fit into one prompt.   Which consideration will inform the company's decision?**

- A. Temperature
- B. Context window
- C. Batch size
- D. Model size

✅ **Answer: B**
> The context window determines how much information can fit into a single prompt. It specifies the number of tokens the foundation model can process at once, affecting the length of input that can be provided. The other options do not directly relate to prompt size. A company wants to make a chatbot 

**Q: A security company is using Amazon Bedrock to run foundation models (FMs). The company wants to ensure that only authorized users invoke the models. The company needs to identify any unauthorized access attempts to set appropriate AWS Identity and Access Management (IAM) policies and roles for future iterations of the FMs.   Which AWS service should the company use to identify unauthorized users that are trying to access Amazon Bedrock?**

- A. AWS Audit Manager
- B. AWS CloudTrail
- C. Amazon Fraud Detector
- D. AWS Trusted Advisor

✅ **Answer: B**
> AWS CloudTrail records API activity and provides a log of access attempts, which helps identify unauthorized users trying to access Amazon Bedrock. The other services are not specifically used for tracking unauthorized access attempts in this context. A company has developed an ML model for image cl

**Q: How can companies use large language models (LLMs) securely on Amazon Bedrock?**

- A. Configure AWS Identity and Access Management (IAM) roles and policies by using least privilege
- B. Enable AWS Audit Manager for automatic model evaluation jobs.
- C. Enable Amazon Bedrock automatic model evaluation jobs.
- D. Use Amazon CloudWatch Logs to make models explainable and to monitor for bias.

✅ **Answer: A**
> Designing clear prompts using IAM roles with least privilege access ensures secure LLMs on Amazon Bedrock by minimizing directly address securing the use of LLMs. A company has terabytes of data in a database that the company can use for business analysis. The company wants to build an AI-based appl

**Q: A research company implemented a chatbot by using a foundation model (FM) from Amazon Bedrock. The chatbot searches for answers to questions from a large database of research papers. After multiple prompt engineering attempts, the company notices that the FM is performing poorly because of the complex scientific terms in the research papers. How can the company improve the performance of the chatbot?**

- A. Use few-shot prompting to define how the FM can answer the questions.
- B. Use domain adaptation fine-tuning to adapt the FM to complex scientific terms.
- C. Change the FM inference parameters.
- D. Clean the research paper data to remove complex scientific terms.

✅ **Answer: B**
> Domain adaptation fine-tuning allows the FM to better understand the complex scientific terms by training it with domain-specific data, improving its performance on such specialized content. The other options are either insufficient or not directly related to handling complex terminology effectively

**Q: A company is using a large language model (LLM) on Amazon Bedrock to build a chatbot. The chatbot processes customer support requests. To resolve a request, the customer and the chatbot must interact a few times.     Which solution gives the LLM the ability to use content from previous customer messages?**

- A. Turn on model invocation logging to collect messages.
- B. Add messages to the model prompt.
- C. Use Amazon Personalize to save conversation history.
- D. Use Provisioned Throughput for the LLM.

✅ **Answer: B**
> To give a large language model (LLM) the ability to use content from previous customer messages in a conversation, the previous messages must be included in the model prompt. This technique is known as prompt engineering and allows the LLM to retain context by incorporating a history of the interact

**Q: A company has a generative AI application that uses a pre-trained foundation model (FM) on Amazon Bedrock. The company wants the FM to include more context by using company information. Which solution meets these requirements MOST cost-effectively?**

- A. Use Amazon Bedrock Knowledge Bases.
- B. Choose a different FM on Amazon Bedrock.
- C. Use Amazon Bedrock Agents.
- D. Deploy a custom model on Amazon Bedrock.

✅ **Answer: A**
> Amazon Bedrock Knowledge Bases let you index and retrieve your company’s documents at inference time, injecting relevant context into the pre-trained FM’s prompts without the cost or complexity of re-training or fine-tuning a custom model. This retrieval-augmented approach delivers up-to-date, domai

**Q: A company is using Amazon Bedrock for a generative AI solution. The solution must integrate a service with vector database storage and vector search capabilities. Which AWS service will meet these requirements?**

- A. Amazon DynamoDB
- B. Amazon OpenSearch Service
- C. Amazon ElastiCache
- D. Amazon Redshift

✅ **Answer: B**
> Amazon OpenSearch Service supports vector database storage and vector search capabilities, which are essential for integrating with generative AI solutions like those on Amazon Bedrock that require efficient similarity search over embeddings. A media streaming platform wants to provide movie recomme

**Q: A company is exploring Amazon Nova models in Amazon Bedrock. The company needs a multimodal model that supports multiple languages. Which Nova model will meet these requirements MOST cost-effectively?**

- A. Nova Lite
- B. Nova Pro
- C. Nova Canvas
- D. Nova Reel

✅ **Answer: A**
> Nova Lite is a multimodal model in Amazon Bedrock that supports multiple languages andis designed the most cost-effective option among the Nova models, making it suitable for organizations seeking efficient, scalable, and economical A company is building a new generative AI chatbot. The chatbot uses

**Q: A company is building a new generative AI chatbot. The chatbot uses an Amazon Bedrock foundation model (FM) to generate responses. During testing, the company notices that the chatbot is prone to prompt injection attacks. What can the company do to secure the chatbot with the LEAST implementation effort?**

- A. Fine-tune the FM to avoid harmful responses.
- B. Use Amazon Bedrock Guardrails content filters and denied topics.
- C. Change the FM to a more secure FM.
- D. Use chain-of-thought prompting to produce secure responses.

✅ **Answer: B**
> Using Amazon Bedrock Guardrails' content filters and denied topics is the quickest and least effort solution to mitigate prompt injection attacks. These guardrails can be configured without model retraining, helping to automatically filter or block unsafe prompts and responses. What does inference r

**Q: A financial institution is using Amazon Bedrock to develop an AI application. The application is hosted in a VPC. To meet regulatory compliance standards, the VPC is not allowed access to any internet traffic. Which AWS service or feature will meet these requirements?**

- A. AWS PrivateLink
- B. Amazon Macie
- C. Amazon CloudFront
- D. Internet gateway

✅ **Answer: A**
> AWS PrivateLink allows secure, private connectivity between VPCs and AWS services without needing internet access, making it suitable for meeting regulatory compliance standards. The other options either do not provide private connectivity or require internet access. A company wants to develop an ed

**Q: A company is using an Amazon Titan foundation model (FM) in Amazon Bedrock. The company needs to supplement the model by using relevant data from the company's private data sources. Which solution will meet this requirement?**

- A. Use a different FM.
- B. Choose a lower temperature value.
- C. Create an Amazon Bedrock knowledge base.
- D. Enable model invocation logging.

✅ **Answer: C**
> Creating an Amazon Bedrock knowledge base allows the company to supplement the foundation model with relevant data from their private data sources. This ensures that the model has access to the additional, context-specific information needed. The other options do not directly address supplementing t

**Q: An AI practitioner trained a custom model on Amazon Bedrock by using a training dataset that contains confidential data. The AI practitioner wants to ensure that the custom model does not generate inference responses based on confidential data. How should the AI practitioner prevent responses based on confidential data?**

- A. Delete the custom model. Remove the confidential data from the training dataset. Retrain the custom
- B. Mask the confidential data in the inference responses by using dynamic data masking.
- C. Encrypt the confidential data in the inference responses by using Amazon SageMaker.
- D. Encrypt the confidential data in the custom model by using AWS Key Management Service (AWS KMS).

✅ **Answer: A**
> To ensure that the custom model does not generate responses based on confidential data, the best approach is to retrain the model without including the confidential data. This prevents the model from learning patterns associated with that sensitive information, thereby avoiding its use in inference.

**Q: A company has a foundation model (FM) that was customized by using Amazon Bedrock to answer customer queries about products. The company wants to validate the model's responses to new types of queries. The company needs to upload a new dataset that Amazon Bedrock can use for validation. Which AWS service meets these requirements?**

- A. Amazon S3
- B. Amazon Elastic Block Store (Amazon EBS)
- C. Amazon Elastic File System (Amazon EFS)
- D. AWS Snowcone

✅ **Answer: A**
> Amazon S3 is the most suitable AWS service for uploading and storing datasets used for validation purposes. It is highly scalable and integrated with Amazon Bedrock, allowing easy access to data for model validation. The other options do not provide the same level of integration or suitability for m

**Q: A company wants to use Amazon Bedrock. The company needs to review which security aspects the company is responsible for when using Amazon Bedrock. Which security aspect will the company be responsible for?**

- A. Patching and updating the versions of Amazon Bedrock
- B. Protecting the infrastructure that hosts Amazon Bedrock
- C. Securing the company's data in transit and at rest
- D. Provisioning Amazon Bedrock within the company network

✅ **Answer: C**
> According to the AWS Shared Responsibility Model, AWS manages the security of the cloud, including the infrastructure and services like Amazon Bedrock. Customers are responsible for security in the cloud, which encompasses protecting their data, managing access controls, and configuring security set

**Q: A company has developed a generative text summarization model by using Amazon Bedrock. The company will use Amazon Bedrock automatic model evaluation capabilities.   Which metric should the company use to evaluate the accuracy of the model?**

- A. Area Under the ROC Curve (AUC) score
- B. F1 score
- C. BERTScore
- D. Real world knowledge (RWK) score

✅ **Answer: C**
> BERTScore is a metric specifically designed for evaluating the quality of text generated by models, particularly in tasks like text summarization and machine translation. It uses contextual embeddings from a pre-trained BERT model to compare generated text with reference text at the word level, maki

**Q: A company is using custom models in Amazon Bedrock for a generative AI application. The company wants to use a company managed encryption key to encrypt the model artifacts that the model customization jobs create. Which AWS service meets these requirements?**

- A. AWS Key Management Service (AWS KMS)
- B. Amazon Inspector
- C. Amazon Macie
- D. AWS Secrets Manager

✅ **Answer: A**
> AWS Key Management Service (AWS KMS) is a fully managed service that allows you to create and control encryption keys used to encrypt your data. It is ideal for scenarios like this, where a company wants to use a custom, company-managed encryption key to protect model artifacts. AWS KMS allows you t

**Q: An AI practitioner is developing a prompt for an Amazon Titan model. The model is hosted on Amazon Bedrock. The AI practitioner is using the model to solve numerical reasoning challenges. The AI practitioner adds the following phrase to the end of the prompt: “Ask the model to show its work by explaining its reasoning step by step.” Which prompt engineering technique is the AI practitioner using?**

- A. Chain-of-thought prompting
- B. Prompt injection
- C. Few-shot prompting
- D. Prompt templating

✅ **Answer: A**
> Chain-of-thought prompting is a technique in prompt engineering where the AI model is encouraged to break down its reasoning process step by step to solve a problem, such as numerical reasoning challenges. By explicitly instructing the model to "show its work by explaining its reasoning step by step

**Q: A company is creating an agent for its application by using Amazon Bedrock Agents. The agent is performing well, but the company wants to improve the agent’s accuracy by providing some specific examples. Which solution meets these requirements?**

- A. Modify the advanced prompts for the agent to include the examples.
- B. Create a guardrail for the agent that includes the examples.
- C. Use Amazon SageMaker Ground Truth to label the examples.
- D. Run a script in AWS Lambda that adds the examples to the training dataset.

✅ **Answer: A**
> Embedding specific input–output examples directly into the agent’s advanced prompt (few-shot prompting) guides the model toward more accurate behavior without retraining or additional tooling. Which option is a benefit of using infrastructure as code (IaC) in machine learning operations (MLOps)?

**Q: A bank is building a chatbot to answer customer questions about opening a bank account. The chatbot will use public bank documents to generate responses. The company will use Amazon Bedrock and prompt engineering to improve the chatbot’s responses. Which prompt engineering technique meets these requirements?**

- A. Complexity-based prompting
- B. Zero-shot prompting
- C. Few-shot prompting
- D. Directional stimulus prompting

✅ **Answer: C**
> Few-shot prompting involves providing the generative AI model with several examples (drawn from public bank documents) to guide it in generating more accurate and relevant responses. This technique helps the chatbot better align its answers with the desired content and format. A company wants to fin

**Q: A company wants to fine-tune an ML model that is hosted on Amazon Bedrock. The company wants to use its own sensitive data that is stored in private databases in a VPC. The data needs to stay within the company’s private network. Which solution will meet these requirements?**

- A. Restrict access to Amazon Bedrock by using an AWS Identity and Access Management (IAM) service
- B. Restrict access to Amazon Bedrock by using an AWS Identity and Access Management (IAM) resource
- C. Use AWS PrivateLink to connect the VPC and Amazon Bedrock.
- D. Use AWS Key Management Service (AWS KMS) keys to encrypt the data.
- A. Use Amazon Transcribe and Amazon Translate to generate subtitles in other languages.
- B. Use Amazon Textract and Amazon Translate to generate subtitles in other languages.
- C. Use Amazon Polly to generate voice-overs in other languages.
- D. Use Amazon Translate to generate voice-overs in other languages.

✅ **Answer: AC**
> AWS PrivateLink enables secure, private connectivity between your VPC and Amazon Bedrock without exposing data to the public internet, ensuring that sensitive data stays within your private network during fine-tuning. A documentary filmmaker wants to reach more viewers. The filmmaker wants to automa

**Q: A design company is using a foundation model (FM) on Amazon Bedrock to generate images for various projects. The company wants to have control over how detailed or abstract each generated image appears Which model parameter should the company modify?**

- A. Model checkpoint
- B. Batch size
- C. Generation step
- D. Token length

✅ **Answer: C**
> The “generation step” parameter controls how detailed or abstract an image appears during generation. By adjusting the number of generation steps, you can influence the level of refinement and detail in the output more steps yield more detailed images, while fewer steps result in more abstract image

**Q: A company wants to create an application by using Amazon Bedrock. The company has a limited budget and prefers flexibility without long-term commitment. Which Amazon Bedrock pricing model meets these requirements?**

- A. On-Demand
- B. Model customization
- C. Provisioned Throughput
- D. Spot Instance

✅ **Answer: A**
> The On-Demand pricing model provides flexibility without requiring a long-term commitment, allowing the company to pay only for the resources used, which fits well with a limited budget. The other options are either not relevant to pricing flexibility or involve specific resource commitments. Which 

**Q: A company is using an Amazon Bedrock base model to summarize documents for an internal use case. The company trained a custom model to improve the summarization quality. Which action must the company take to use the custom model through Amazon Bedrock?**

- A. Purchase Provisioned Throughput for the custom model.
- B. Deploy the custom model in an Amazon SageMaker endpoint for real-time inference.
- C. Register the model with the Amazon SageMaker Model Registry.
- D. Grant access to the custom model in Amazon Bedrock.

✅ **Answer: A**
> https://docs.aws.amazon.com/bedrock/latest/userguide/model-customization-use.html?form=MG0AV3 ---

**Q: A company needs to choose a model from Amazon Bedrock to use internally. The company must identify a model that generates responses in a style that the company's employees prefer. What should the company do to meet these requirements?**

- A. Evaluate the models by using built-in prompt datasets.
- B. Evaluate the models by using a human workforce and custom prompt datasets.
- C. Use public model leaderboards to identify the model.
- D. Use the model InvocationLatency runtime metrics in Amazon CloudWatch when trying models.

✅ **Answer: B**
> Evaluating models using a human workforce and custom prompt datasets ensures that the model generates responses in the style that aligns with the company’s preferences. The other options either do not provide direct feedback on style preferences or are not specific enough for determining suitability

**Q: A company wants to build an interactive application for children that generates new stories based on classic stories. The company wants to use Amazon Bedrock and needs to ensure that the results and topics are appropriate for children. Which AWS service or feature will meet these requirements?**

- A. Amazon Rekognition
- B. Amazon Bedrock playgrounds
- C. Guardrails for Amazon Bedrock
- D. Agents for Amazon Bedrock

✅ **Answer: C**
> Guardrails for Amazon Bedrock can help ensure that the output generated by Amazon Bedrock is appropriate for children. Guardrails are used to apply content moderation, guidelines, and ensure safety by filtering potentially harmful or inappropriate content, which is essential when building an interac

**Q: An AI practitioner is using an Amazon Bedrock base model to summarize session chats from the customer service department. The AI practitioner wants to store invocation logs to monitor model input and output data. Which strategy should the AI practitioner use?**

- A. Configure AWS CloudTrail as the logs destination for the model.
- B. Enable model invocation logging in Amazon Bedrock.
- C. Configure AWS Audit Manager as the logs destination for the model.
- D. Configure model invocation logging in Amazon EventBridge.

✅ **Answer: B**
> Enabling invocation logging in Amazon Bedrock allows the AI practitioner to monitor and store the input and output data for model invocations. The other options are not directly used for logging model invocations in Amazon Bedrock. A company is building an ML model to analyze archived data. The comp

**Q: A medical company deployed a disease detection model on Amazon Bedrock. To comply with privacy policies, the company wants to prevent the model from including personal patient information in its responses. The company also wants to receive notification when policy violations occur. Which solution meets these requirements?**

- A. Use Amazon Macie to scan the model's output for sensitive data and set up alerts for potential
- B. Configure AWS CloudTrail to monitor the model's responses and create alerts for any detected personal
- C. Use Guardrails for Amazon Bedrock to filter content. Set up Amazon CloudWatch alarms for notification
- D. Implement Amazon SageMaker Model Monitor to detect data drift and receive alerts when model quality

✅ **Answer: C**
> Guardrails for Amazon Bedrock can be used to filter content and ensure that personal patient information is not included in model responses. Setting up Amazon CloudWatch alarms allows the company to receive notifications when policy violations occur. The other options are not specifically designed f

**Q: A large retailer receives thousands of customer support inquiries about products every day. The customer support inquiries need to be processed quickly. The company wants to implement Agents for Amazon Bedrock. What are the key benefits of using Amazon Bedrock agents that could help this retailer?**

- A. Generation of custom foundation models (FMs) to predict customer needs
- B. Automation of repetitive tasks and orchestration of complex workflows
- C. Automatically calling multiple foundation models (FMs) and consolidating the results
- D. Selecting the foundation model (FM) based on predefined criteria and metrics

✅ **Answer: B**
> Amazon Bedrock agents help automate repetitive tasks and orchestrate complex workflows, which is ideal for handling thousands of customer support inquiries efficiently. This helps reduce response times and improves productivity. The other options do not directly address automation and orchestration 

**Q: A social media company wants to prevent users from posting discriminatory content on the company's application. The company wants to use Amazon Bedrock as part of the solution. How can the company use Amazon Bedrock to meet these requirements?**

- A. Give users the ability to interact based on user preferences.
- B. Block interactions related to predefined topics.
- C. Restrict user conversations to predefined topics.
- D. Provide a variety of responses to select from for user engagement.
- A. It represents the model's internal understanding of relationships
- B. It is only used for image processing
- C. It enables semantic similarities between different inputs
- D. It requires human supervision to maintain
- E. It must be stored in a specific database type
- A. Semantic search implementation
- B. Website content management

✅ **Answer: A, C**
> Amazon Bedrock’s built-in content moderation lets you define categories or keywords (e.g., hate speech, discriminatory language) and automatically block or filter any user inputs or outputs that fall under those topics. By configuring Bedrock’s safety filters with your predefined “disallowed” catego

**Q: A company has signed up for Amazon Bedrock access to build applications. The company wants to restrict employee access to specific models available on Amazon Bedrock. Which solution meets these requirements?**

- A. Use AWS Identity and Access Management (IAM) policies to restrict model access.
- B. Use AWS Security Token Service (AWS STS) to generate temporary credentials for model use.
- C. Use AWS Identity and Access Management (IAM) service roles to restrict model subscription.
- D. Use Amazon Inspector to monitor model access.

✅ **Answer: A**
> With IAM policies you can grant or deny Bedrock API actions scoped to specific model ARNs, ensuring employees can only invoke the exact models you authorize. Which ML technique uses training data that is labeled with the correct output values?

**Q: A company uses a third-party model on Amazon Bedrock to analyze confidential documents. The company is concerned about data privacy. Which statement describes how Amazon Bedrock protects data privacy?**

- A. User inputs and model outputs are anonymized and shared with third-party model providers.
- B. User inputs and model outputs are not shared with any third-party model providers.
- C. User inputs are kept confidential, but model outputs are shared with third-party model providers.
- D. User inputs and model outputs are redacted before the inputs and outputs are shared with third-party

✅ **Answer: B**
> Amazon Bedrock processes your data entirely within AWS’s secure environment and does not forward your inputs or the generated outputs back to the model vendor, ensuring that your confidential documents remain private. An animation company wants to provide subtitles for its content. Which AWS service

**Q: A company wants to set up private access to Amazon Bedrock APIs from the company’s AWS account. The company also wants to protect its data from internet exposure. Which solution meets these requirements?**

- A. Use Amazon CloudFront to restrict access to the company’s private content.
- B. Use AWS Glue to set up data encryption across the company’s data catalog.
- C. Use AWS Lake Formation to manage centralized data governance and cross-account data sharing.
- D. Use AWS PrivateLink to configure a private connection between the company’s VPC and Amazon

✅ **Answer: D**
> AWS PrivateLink enables private connectivity between your VPC and Amazon Bedrock APIs without exposing data to the public internet, ensuring that all API calls and data transfers remain secure and private within your AWS account. A company receives a large amount of unstructured user feedback in tex

**Q: A company uses Amazon Bedrock to implement a generative AI assistant on a website. The AI assistant helps customers with product recommendations and purchasing decisions. The company wants to measure the direct impact of the AI assistant on sales performance. Which metric will meet these requirements?**

- A. The conversion rate of customers who purchase products after AI assistant interactions.
- B. The number of customer interactions with the AI assistant
- C. Sentiment analysis scores from customer feedback after AI assistant interactions
- D. Natural language understanding accuracy rates

✅ **Answer: A**
> Conversion rate directly measures the impact of the AI assistant on sales performance by quantifying the percentage of customers who make a purchase after interacting with the assistant. This metric links AI engagement to actual sales outcomes. Which AWS service or feature stores embeddings in a vec

**Q: A company wants to build an AI assistant to provide responses to user queries. The AI assistant must evaluate specific data sources, query external APIs, generate response options, and compare and prioritize response options. Which Amazon Bedrock feature or resource will meet these requirements?**

- A. Prompt Management
- B. Response streaming
- C. Knowledge Bases
- D. Agents

✅ **Answer: D**
> Amazon Bedrock Agents enable AI assistants to interact with specific data sources, query external APIs, generate and compare response options, and prioritize results, making them the ideal feature for building advanced, task-oriented chatbots with decision-making and orchestration capabilities. An A


## 🟢 SageMaker

**Q: A company uses Amazon SageMaker for its ML pipeline in a production environment. The company has large input data sizes up to 1 GB and processing times up to 1 hour. The company needs near real-time latency. Which SageMaker inference option meets these requirements?**

- A. Real-time inference
- B. Serverless inference
- C. Asynchronous inference
- D. Batch transform

✅ **Answer: C**
> Asynchronous inference is suitable for handling large input data and long processing times while still providing responses without blocking other requests. It allows for near real-time latency, whereas the other options are less suitable given the input size and processing time constraints. A compan

**Q: A social media company wants to use a large language model (LLM) to summarize messages. The company has chosen a few LLMs that are available on Amazon SageMaker JumpStart. The company wants to compare the generated output toxicity of these models. Which strategy gives the company the ability to evaluate the LLMs with the LEAST operational overhead?**

- A. Crowd-sourced evaluation
- B. Automatic model evaluation
- C. Model evaluation with human workers
- D. Reinforcement learning from human feedback (RLHF)

✅ **Answer: B**
> Automatic model evaluation is the strategy that allows the company to evaluate the LLMs with the least operational overhead. This method leverages automated tools and processes to assess the toxicity or quality of the generated output without the need for manual intervention or crowd-sourced input. 

**Q: A company is monitoring a predictive model by using Amazon SageMaker Model Monitor. The company notices data drift beyond a defined threshold. The company wants to mitigate a potentially adverse impact on the predictive model. Which solution will meet these requirements?**

- A. Restart the SageMaker AI endpoint.
- B. Adjust the monitoring sensitivity.
- C. Re-train the model with fresh data.
- D. Set up experiments tracking.

✅ **Answer: C**
> When Amazon SageMaker Model Monitor detects data drift beyond a defined threshold, it indicates that the current data differs from what the model was trained on. Retraining the model with recent data ensures it adapts to new patterns and maintains predictive accuracy. A financial company uses a gene

**Q: Which functionality does Amazon SageMaker Clarify provide?**

- A. Integrates a Retrieval Augmented Generation (RAG) workflow
- B. Monitors the quality of ML models in production
- C. Documents critical details about ML models
- D. Identifies potential bias during data preparation

✅ **Answer: D**
> Amazon SageMaker Clarify helps detect potential bias in datasets and models during data preparation, training, and deployment. It also provides tools for explainability. The other options are functionalities that do not directly match SageMaker Clarify's core features. A company is developing a new 

**Q: A company is building an ML model to analyze archived data. The company must perform inference on large datasets that are multiple GBs in size. The company does not need to access the model predictions immediately. Which Amazon SageMaker inference option will meet these requirements?**

- A. Batch transform
- B. Real-time inference
- C. Serverless inference
- D. Asynchronous inference

✅ **Answer: A**
> Batch transform is ideal for processing large datasets that do not require real-time predictions. It allows the company to perform inference on multiple GBs of data efficiently without needing immediate results. The other options are more suitable for scenarios requiring real-time or near real-time 

**Q: A company needs to use Amazon SageMaker for model training and inference. The company must comply with regulatory requirements to run SageMaker jobs in an isolated environment without internet access. Which solution will meet these requirements?**

- A. Run SageMaker training and inference by using SageMaker Experiments.
- B. Run SageMaker training and inference by using network isolation.
- C. Encrypt the data at rest by using encryption for SageMaker geospatial capabilities.
- D. Associate appropriate AWS Identity and Access Management (IAM) roles with the SageMaker jobs.

✅ **Answer: B**
> Network isolation in Amazon SageMaker allows you to run training and inference jobs in an environment that does not have access to the internet. This helps ensure that the data and the model do not inadvertently access external resources, meeting regulatory compliance requirements for isolated envir

**Q: What is the purpose of Amazon SageMaker Model Monitor?**

- A. To train models faster
- B. To detect data drift and model performance degradation
- C. To serve models for inference
- D. To create training datasets

✅ **Answer: B**
> Amazon SageMaker Model Monitor continuously monitors deployed machine learning models in production. It detects data drift, model drift, bias drift, and feature distribution changes. This helps ensure that model performance remains reliable over time and alerts teams when retraining or investigation

**Q: A company wants to build an ML model by using Amazon SageMaker. The company needs to share and manage variables for model development across multiple teams. Which SageMaker feature meets these requirements?**

- A. Amazon SageMaker Feature Store
- B. Amazon SageMaker Data Wrangler
- C. Amazon SageMaker Clarify
- D. Amazon SageMaker Model Cards

✅ **Answer: A**
> Amazon SageMaker Feature Store is a centralized repository for storing and managing features, allowing multiple teams to share and reuse variables (features) for model development. The other options serve different purposes, such as data preprocessing or model documentation. A company wants to use g

**Q: A company is using Amazon SageMaker Studio notebooks to build and train ML models. The company stores the data in an Amazon S3 bucket. The company needs to manage the flow of data from Amazon S3 to SageMaker Studio notebooks. Which solution will meet this requirement?**

- A. Use Amazon Inspector to monitor SageMaker Studio.
- B. Use Amazon Macie to monitor SageMaker Studio.
- C. Configure SageMaker to use a VPC with an S3 endpoint.
- D. Configure SageMaker to use S3 Glacier Deep Archive.

✅ **Answer: C**
> Configuring Amazon SageMaker to use a VPC with an S3 endpoint ensures secure, direct, and managed data flow between Amazon S3 and SageMaker Studio notebooks. This setup avoids public internet exposure and maintains data integrity during transfers. The other options do not provide a solution for mana

**Q: A retail store wants to predict the demand for a specific product for the next few weeks by using the Amazon SageMaker DeepAR forecasting algorithm. Which type of data will meet this requirement?**

- A. Text data
- B. Image data
- C. Time series data
- D. Binary data

✅ **Answer: C**
> The Amazon SageMaker DeepAR forecasting algorithm is specifically designed for forecasting scalar (onedimensional) time series data using recurrent neural networks (RNNs). It excels when trained on datasets containing hundreds of related time series, enabling it to learn patterns across multiple ser

**Q: Which option is a benefit of using Amazon SageMaker Model Cards to document AI models?**

- A. Providing a visually appealing summary of a model’s capabilities.
- B. Standardizing information about a model’s purpose, performance, and limitations.
- C. Reducing the overall computational requirements of a model.
- D. Physically storing models for archival purposes.

✅ **Answer: B**
> Amazon SageMaker Model Cards provide a structured way to document key details about AI models, including their intended use, performance metrics, and limitations. This helps organizations maintain transparency, compliance, and governance in AI model development, making it easier to track and manage 

**Q: An AI practitioner is evaluating the performance of an Amazon SageMaker model. The AI practitioner must choose a performance metric. The metric must show the ratio of the number of correctly classified items to the total number of correctly and incorrectly classified items. Which metric meets these requirements?**

- A. Accuracy
- B. Precision
- C. F1 score
- D. Recall

✅ **Answer: A**
> Accuracy is defined as the number of correctly classified items (both true positives and true negatives) divided by the total number of items evaluated (the sum of true positives, true negatives, false positives, and false negatives), matching exactly the ratio described. An ecommerce company receiv

**Q: An AI practitioner who has minimal ML knowledge wants to predict employee attrition without writing code. Which Amazon SageMaker feature meets this requirement?**

- A. SageMaker Canvas
- B. SageMaker Clarify
- C. SageMaker Model Monitor
- D. SageMaker Data Wrangler

✅ **Answer: A**
> SageMaker Canvas provides a no-code visual interface that allows users with minimal ML knowledge to build, train, and deploy models for predictions, such as employee attrition, without writing any code. A company is using AI to improve its services. The company needs to ensure that the AI system is 

**Q: A company is using Amazon SageMaker to deploy a model that identifies if social media posts contain certain topics. The company needs to show how different input features influence model behavior.   Which SageMaker feature meets these requirements?**

- A. SageMaker Canvas
- B. SageMaker Clarify
- C. SageMaker Feature Store
- D. SageMaker Ground Truth

✅ **Answer: B**
> SageMaker Clarify provides tools for model interpretability, allowing you to visualize and understand how different input features influence the behavior and predictions of your deployed model. A company wants to assess internet quality in remote areas of the world. The company needs to collect inte

**Q: What is the primary benefit of using Amazon SageMaker JumpStart?**

- A. To reduce inference costs
- B. To access pre-trained models and solutions
- C. To automatically label data
- D. To monitor model performance
- A. Model versioning and reproducibility
- B. Automated testing and validation
- C. Using only cloud-based services
- D. Minimizing documentation
- E. Avoiding monitoring in production

✅ **Answer: A, B**
>  SageMaker JumpStart provides access to hundreds of pre-trained models, built-in algorithms, and end-to-end ML solutions, enabling faster time-to-market for ML projects.


## 🔵 Prompt Engineering & Inference

**Q: A company wants to use a large language model (LLM) to develop a conversational agent. The company needs to prevent the LLM from being manipulated with common prompt engineering techniques to perform undesirable actions or expose sensitive information. Which action will reduce these risks?**

- A. Create a prompt template that teaches the LLM to detect attack patterns.
- B. Increase the temperature parameter on invocation requests to the LLM.
- C. Avoid using LLMs that are not listed in Amazon SageMaker.
- D. Decrease the number of input tokens on invocations of the LLM.

✅ **Answer: A**
> Creating a prompt template that helps the LLM detect common attack patterns can reduce the risk of prompt injection and other undesirable manipulations. The other options do not effectively address the risk of prompt manipulation or unauthorized use. A company is using the Generative AI Security Sco

**Q: Which prompting attack directly exposes the configured behavior of a large language model (LLM)?**

- A. Prompted persona switches
- B. Exploiting friendliness and trust
- C. Ignoring the prompt template
- D. Extracting the prompt template

✅ **Answer: D**
> "Extracting the prompt template" is a type of prompting attack that involves directly exposing the configured behavior or the underlying system prompt of a large language model (LLM). This attack can reveal sensitive details about how the model operates, including its internal instructions or restri

**Q: A company wants to use a large language model (LLM) to generate concise, feature-specific descriptions for the company’s products. Which prompt engineering technique meets these requirements?**

- A. Create one prompt that covers all products. Edit the responses to make the responses more specific, concise, and tailored to each product.
- B. Create prompts for each product category that highlight the key features. Include the desired output format and length for each prompt response.
- C. Include a diverse range of product features in each prompt to generate creative and unique descriptions.
- D. Provide detailed, product-specific prompts to ensure precise and customized descriptions.

✅ **Answer: B**
> To generate concise, feature-specific descriptions for each product, the company should create prompts tailored to specific product categories. By highlighting the key features of each product category in the prompt, the model can focus on generating descriptions that are relevant and aligned with t

**Q: A company wants to enhance response quality for a large language model (LLM) for complex problemsolving tasks. The tasks require detailed reasoning and a step-by-step explanation process. Which prompt engineering technique meets these requirements?**

- A. Few-shot prompting
- B. Zero-shot prompting
- C. Directional stimulus prompting
- D. Chain-of-thought prompting

✅ **Answer: D**
> Chain-of-thought prompting is specifically designed to enhance the reasoning capabilities of a large language model (LLM) by encouraging it to provide step-by-step explanations for complex problem-solving tasks. This approach helps the model break down a problem into smaller, logical steps, ensuring

**Q: A company wants to use a large language model (LLM) to generate product descriptions. The company wants to give the model example descriptions that follow a format. Which prompt engineering technique will generate descriptions that match the format?**

- A. Zero-shot prompting
- B. Chain-of-thought prompting
- C. One-shot prompting
- D. Few-shot prompting

✅ **Answer: D**
> Few-shot prompting provides the model with several example product descriptions that follow your desired format, enabling it to learn the pattern and generate new descriptions in the same style without further training. A bank is fine-tuning a large language model (LLM) on Amazon Bedrock to assist c

**Q: What is the difference between zero-shot, one-shot, and few-shot learning in generative AI?**

- A. They refer to different model architectures
- B. They refer to the number of examples provided in the prompt
- C. They refer to different training datasets
- D. They refer to different inference speeds
- A. Amazon Textract
- B. Amazon Comprehend
- C. Amazon Polly
- D. Amazon Translate
- E. Amazon Transcribe

✅ **Answer: A, B**
> These terms describe how many examples are included in the prompt: Zero-shot learning: No examples are provided, only instructions.

**Q: A company notices that its foundation model (FM) generates images that are unrelated to the prompts. The company wants to modify the prompt techniques to decrease unrelated images.     Which solution meets these requirements?**

- A. Use zero-shot prompts.
- B. Use negative prompts.
- C. Use positive prompts.
- D. Use ambiguous prompts.

✅ **Answer: B**
> Negative prompts are used to explicitly instruct the model about what to avoid or not generate. By providing the model with specific guidance on what is not desired (e.g., by including terms or concepts that should not appear in the image), the model can better focus on generating relevant and relat

**Q: How does top-p (nucleus) sampling differ from traditional temperature-based sampling?**

- A. It samples from the smallest possible token set
- B. It selectively samples from tokens that sum to probability p
- C. It always produces deterministic output
- D. It only works with specific model architectures

✅ **Answer: B**
> Top-p (nucleus) sampling: Dynamically selects tokens based on cumulative probability

**Q: Which prompting technique can protect against prompt injection attacks?**

- A. Adversarial prompting
- B. Zero-shot prompting
- C. Least-to-most prompting
- D. Chain-of-thought prompting

✅ **Answer: A**
> Adversarial prompting is a technique used to defend against prompt injection attacks by crafting inputs that are specifically designed to identify and neutralize malicious prompts. This approach involves generating prompts that can detect and mitigate adversarial inputs, thereby enhancing the robust

**Q: Which scenario describes a potential risk and limitation of prompt engineering in the context of a generative AI model?**

- A. Prompt engineering does not ensure that the model always produces consistent and deterministic outputs, eliminating the need for validation.
- B. Prompt engineering could expose the model to vulnerabilities such as prompt injection attacks.
- C. Properly designed prompts reduce but do not eliminate the risk of data poisoning or model hijacking.
- D. Prompt engineering does not ensure that the model will consistently generate highly reliable outputs when working with real-world data.
- A. Generation of content embeddings
- B. Generation of embeddings for user queries
- C. Creation of the search index
- D. Retrieval of relevant content

✅ **Answer: AC**
> A key risk in prompt engineering is prompt injection, where attackers manipulate input prompts to alter a model's behavior or produce unintended outputs. This vulnerability arises from the model's sensitivity to input structure and content, making it a critical limitation in secure prompt design. A 

**Q: A grocery store wants to create a chatbot to help customers find products in the store. The chatbot must check the inventory in real time and provide the product location in the store. Which prompt engineering technique should the store use to build the chatbot?**

- A. Zero-shot prompting
- B. Few-shot prompting
- C. Least-to-most prompting
- D. Reasoning and acting (ReAct) prompting

✅ **Answer: D**
> ReAct prompting interleaves the model’s chain-of-thought reasoning with explicit “actions” (such as calling your real-time inventory API), then uses the API response to inform its final answer. By structuring your prompts to have the LLM think, choose the “CheckInventory” action with the product nam

**Q: An ecommerce company is deploying a chatbot. The chatbot will give users the ability to ask questions about the company’s products and receive details on users’ orders. The company must implement safeguards for the chatbot to filter harmful content from the input prompts and chatbot responses. Which AWS feature or resource meets these requirements?**

- A. Amazon Bedrock Guardrails
- B. Amazon Bedrock Agents
- C. Amazon Bedrock inference APIs
- D. Amazon Bedrock custom models

✅ **Answer: A**
> Amazon Bedrock Guardrails enable you to implement safeguards that filter out harmful or inappropriate content in both user input prompts and chatbot responses, ensuring safe and compliant chatbot interactions. A company wants to learn about generative AI applications in an experimental environment. 

**Q: A research group wants to test different generative AI models to create research papers. The research group has defined a prompt and needs a method to assess the models’ output. The research group wants to use a team of scientists to perform the output assessments. Which solution will meet these requirements?**

- A. Use automatic evaluation on Amazon Personalize.
- B. Use content moderation on Amazon Rekognition.
- C. Use model evaluation on Amazon Bedrock.
- D. Use sentiment analysis on Amazon Comprehend.

✅ **Answer: C**
> Amazon Bedrock provides model evaluation capabilities, allowing a team of scientists to manually assess and compare the outputs of different generative AI models based on defined prompts and criteria. This meets the requirement for human-in-the-loop model output evaluation. An AI practitioner wants 

**Q: What is prompt engineering in the context of generative AI?**

- A. A method of hardware optimization
- B. A technique for designing the physical structure of AI models
- C. The process of crafting effective input prompts to guide model outputs
- D. A way to reduce energy consumption in AI systems

✅ **Answer: C**
> Prompt engineering is the practice of carefully designing and refining input instructions (prompts) to guide a generative model toward producing accurate, relevant, and structured outputs. It can involve adding context, constraints, examples, or formatting instructions. Which of the following is a p


## 🟣 RAG & Knowledge Base

**Q: Which AWS service or feature stores embeddings in a vector database for use with foundation models (FMs) and Retrieval Augmented Generation (RAG)?**

- A. Amazon SageMaker Ground Truth
- B. Amazon OpenSearch Service
- C. Amazon Transcribe
- D. Amazon Textract

✅ **Answer: B**
> Amazon OpenSearch Service provides a vector database capability to store and search embeddings, which are essential for powering Retrieval Augmented Generation (RAG) workflows and integrating with foundation models (FMs) in generative AI solutions. T Which scenario represents a practical use case fo

**Q: A company wants to implement a large language model (LLM) based chatbot to provide customer service agents with real-time contextual responses to customers' inquiries. The company will use the company's policies as the knowledge base. Which solution will meet these requirements MOST cost-effectively?**

- A. Retrain the LLM on the company policy data.
- B. Fine-tune the LLM on the company policy data.
- C. Implement Retrieval Augmented Generation (RAG) for in-context responses.
- D. Use pre-training and data augmentation on the company policy data.

✅ **Answer: C**
> Retrieval Augmented Generation (RAG) integrates external data sources with LLMs to produce accurate and contextually relevant outputs without the need for extensive retraining. By connecting the chatbot to the company's policy documents, RAG enables the model to retrieve pertinent information in rea

**Q: What is the purpose of vector embeddings in a large language model (LLM)?**

- A. Splitting text into manageable pieces of data
- B. Grouping a set of characters to be treated as a single unit
- C. Providing the ability to mathematically compare texts
- D. Providing the count of every word in the input
- A. Host the model on premises by using AWS Outposts.
- B. Use the Amazon Bedrock API.
- C. Use AWS PrivateLink and a VPC.
- D. Host the Amazon Bedrock API on premises.

✅ **Answer: BC**
> Embeddings convert text into high-dimensional vectors that capture semantic relationships, allowing you to compute distances or similarities between pieces of text for tasks like retrieval or clustering. A company wants to fine-tune a foundation model (FM) by using AWS services. The company needs to

**Q: A company is implementing intelligent agents to provide conversational search experiences for its customers. The company needs a database service that will support storage and queries of embeddings from a generative AI model as vectors in the database. Which AWS service will meet these requirements?**

- A. Amazon Athena
- B. Amazon Aurora PostgreSQL
- C. Amazon Redshift
- D. Amazon EMR

✅ **Answer: B**
> Amazon Aurora PostgreSQL is a relational database service that supports a wide range of applications, including those that require vector-based operations. Specifically, Aurora PostgreSQL can be extended with vector search capabilities using extensions like pgvector. This extension allows you to sto

**Q: An airline company wants to build a conversational AI assistant to answer customer questions about flight schedules, booking, and payments. The company wants to use large language models (LLMs) and a knowledge base to create a text-based chatbot interface. Which solution will meet these requirements with the LEAST development effort?**

- A. Train models on Amazon SageMaker Autopilot.
- B. Develop a Retrieval Augmented Generation (RAG) agent by using Amazon Bedrock.
- C. Create a Python application by using Amazon Q Developer.
- D. Fine-tune models on Amazon SageMaker Jumpstart.

✅ **Answer: B**
> Amazon Bedrock allows quick integration of large language models with a knowledge base using RAG architecture, enabling accurate and dynamic responses based on up-to-date information. This approach requires minimal development effort while leveraging powerful generative capabilities. What is tokeniz

**Q: RAG improves LLMs by incorporating information from external data sources at query time. A company wants to create an AI solution to generate images and descriptions for a product catalog. The company needs to select a foundation model (FM) for this solution. The company must consider the output types of each FM. Which FM characteristic is the company evaluating?**

- A. Latency
- B. Model size
- C. Model customization
- D. Modality

✅ **Answer: D**
> Modality refers to the types of input and output data a foundation model can handle, such as text, images, or both. Evaluating modality ensures the selected FM can generate both images and text descriptions for the product catalog. A company wants to use an ML model to analyze customer reviews on so

**Q: What is the purpose of chunking in Retrieval Augmented Generation (RAG)?**

- A. To avoid database storage limitations for large text documents by storing parts or chunks of the text
- B. To improve efficiency by avoiding the need to convert large text into vector embeddings
- C. To improve the contextual relevancy of results retrieved from the vector index
- D. To decrease the cost of storage by storing parts or chunks of the text

✅ **Answer: C**
> By splitting large documents into smaller, semantically coherent chunks, the retrieval system can match and return only the most context-relevant segments for a given query, enhancing the precision and accuracy of the generated responses. A company is developing an editorial assistant application th

**Q: Which statement presents an advantage of using Retrieval Augmented Generation (RAG) for natural language processing (NLP) tasks?**

- A. RAG can use external knowledge sources to generate more accurate and informative responses.
- B. RAG is designed to improve the speed of language model training.
- C. RAG is primarily used for speech recognition tasks.
- D. RAG is a technique for data augmentation in computer vision tasks.

✅ **Answer: A**
> By retrieving relevant documents or data at inference time and conditioning the generation on that external knowledge, RAG enriches model outputs with up-to-date, domain-specific information, boosting accuracy and informativeness without retraining the core model. A company has created a custom mode

**Q: A company is making a chatbot. The chatbot uses Amazon Lex and Amazon OpenSearch Service. The chatbot uses the company's private data to answer questions. The company needs to convert the data into a vector representation before storing the data in a database. Which type of foundation model (FM) meets these requirements?**

- A. Text completion model
- B. Instruction following model
- C. Text embeddings model
- D. Image generation model

✅ **Answer: C**
> Text embeddings models transform input text into high-dimensional vector representations, making them ideal for storing and retrieving your private data in a vector database for the chatbot. A company wants to use a large language model (LLM) to generate product descriptions. The company wants to gi

**Q: Which feature of Amazon OpenSearch Service gives companies the ability to build vector database applications?**

- A. Integration with Amazon S3 for object storage
- B. Support for geospatial indexing and queries
- C. Scalable index management and nearest neighbor search capability
- D. Ability to perform real-time analysis on streaming data

✅ **Answer: C**
> The scalable index management and nearest neighbor search capability in Amazon OpenSearch Service enables companies to build vector database applications, which are crucial for tasks like similarity search in AI models. The other options do not specifically provide the vector search functionality. W

**Q: Which option describes embeddings in the context of AI?**

- A. A method for compressing large datasets
- B. An encryption method for securing sensitive data
- C. A method for visualizing high-dimensional data
- D. A numerical method for data representation in a reduced dimensionality space

✅ **Answer: D**
> Embeddings are numerical representations of data, such as words, images, or items, in a lowerdimensional vector space. They capture semantic relationships and patterns in the data, enabling models to process and compare inputs efficiently. A company is building an AI application to summarize books o

**Q: Which statement correctly describes embeddings in generative AI?**

- A. Embeddings represent data as high-dimensional vectors that capture semantic relationships.
- B. Embeddings is a technique that searches data to find the most helpful information to answer natural language questions.
- C. Embeddings reduce the hardware requirements of a model by using a less precise data type for the weights and activations.
- D. Embeddings provide the ability to store and retrieve data for generative AI applications.

✅ **Answer: A**
> Embeddings map inputs like words, sentences, or documents into continuous vector spaces where semantic similarity corresponds to geometric proximity, enabling models to reason about meaning and relationships mathematically. A company wants to add generative AI functionality to its application by int

**Q: What is the primary advantage of using Amazon Aurora with pgvector for AI applications?**

- A. It provides serverless computing capabilities
- B. It enables vector similarity search within a relational database
- C. It automatically generates AI models
- D. It provides pre-trained language models
- A. Natural language understanding
- B. Website hosting capabilities
- C. Semantic search functionality
- D. Email server functionality
- E. Network monitoring

✅ **Answer: A, C**
>  Amazon Aurora with pgvector enables vector similarity search operations within a relational database, allowing organizations to:

**Q: An online media streaming company wants to give its customers the ability to perform natural languagebased image search and filtering. The company needs a vector database that can help with similarity searches and nearest neighbor queries. Which AWS service meets these requirements?**

- A. Amazon Comprehend
- B. Amazon Personalize
- C. Amazon Polly
- D. Amazon OpenSearch Service

✅ **Answer: D**
> Amazon OpenSearch Service supports vector search capabilities, allowing you to perform similarity searches and nearest neighbor queries - key requirements for natural language-based image search and filtering. A company is building a generative AI tool. The company will use internal documents to cus

**Q: What is the purpose of embeddings in machine learning?**

- A. To compress images
- B. To represent data as dense numerical vectors
- C. To encrypt sensitive information
- D. To reduce training time
- A. Guardrails for content filtering
- B. Model customization options
- C. Prompt management capabilities
- D. Watermark detection for AI-generated content
- E. Knowledge base integration

✅ **Answer: A, D**
>  Embeddings convert discrete data (like words, images, or categorical features) into dense numerical vectors that capture semantic relationships and can be processed by ML algorithms.

**Q: A company has guidelines for data storage and deletion.  Which data governance strategy does this describe?**

- A. Data de-identification
- B. Data quality standards
- C. Data retention
- D. Log storage

✅ **Answer: C**
> Data retention refers to the policies and practices that define how long data is stored and when it should be deleted, ensuring compliance with organizational guidelines and regulatory requirements. A company needs to apply numerical transformations to a set of images to transpose and rotate the ima

**Q: A company is developing a generative AI application to automatically generate product descriptions for an ecommerce website. The product descriptions must consist of paragraphs of text that are consistent in style and tone. The application must generate thousands of unique descriptions each day. Which type of generative model will meet these requirements?**

- A. A variational autoencoder (VAE) model
- B. A transformer-based model
- C. A diffusion model
- D. A generative adversarial network (GAN) model

✅ **Answer: B**
> Transformer-based models, such as large language models, are designed to generate coherent and contextually consistent text at scale. They are well-suited for creating thousands of unique, styled product descriptions daily. An AI practitioner has trained a model on a training dataset. The model perf


## 🟡 Foundation Models & LLMs

**Q: A company has fine-tuned a large language model (LLM) to answer questions for a help desk. The company wants to determine if the fine-tuning has enhanced the model's accuracy. Which metric should the company use for the evaluation?**

- A. Precision
- B. Time to first token
- C. F1 score
- D. Word error rate

✅ **Answer: C**
> The F1 score is a metric that combines precision and recall into a single value, providing a balance between the two. It is particularly useful in evaluating models where there is an uneven class distribution, as it considers both false positives and false negatives. The F1 score is calculated as th

**Q: A bank has fine-tuned a large language model (LLM) to expedite the loan approval process. During an external audit of the model, the company discovered that the model was approving loans at a faster pace for a specific demographic than for other demographics. How should the bank fix this issue MOST cost-effectively?**

- A. Include more diverse training data. Fine-tune the model again by using the new data.
- B. Use Retrieval Augmented Generation (RAG) with the fine-tuned model.
- C. Use AWS Trusted Advisor checks to eliminate bias.
- D. Pre-train a new LLM with more diverse training data.
- A. AWS CloudTrail
- B. Amazon CloudWatch
- C. AWS Audit Manager
- D. Amazon S3 Intelligent-Tiering
- E. Amazon S3 Standard

✅ **Answer: A, D**
> The issue described is a case of bias in the model’s decision-making process, where the model is showing a preference for a specific demographic. The most cost-effective way to address this is to include more diverse training data that better represents all demographics. By fine-tuning the model wit

**Q: A social media company wants to use a large language model (LLM) for content moderation. The company wants to evaluate the LLM outputs for bias and potential discrimination against specific groups or individuals. Which data source should the company use to evaluate the LLM outputs with the LEAST administrative effort?**

- A. User-generated content
- B. Moderation logs
- C. Content moderation guidelines
- D. Benchmark datasets

✅ **Answer: D**
> Benchmark datasets are standardized datasets specifically designed for evaluating models for bias and fairness, allowing for efficient assessment with minimal administrative effort. The other options would require more manual processing and might not provide a consistent basis for evaluating bias an

**Q: Which strategy evaluates the accuracy of a foundation model (FM) that is used in image classification tasks?**

- A. Calculate the total cost of resources used by the model.
- B. Measure the model's accuracy against a predefined benchmark dataset.
- C. Count the number of layers in the neural network.
- D. Assess the color accuracy of images processed by the model.
- A. Include fairness metrics for model evaluation.
- B. Adjust the temperature parameter of the model.
- C. Modify the training data to mitigate bias.
- D. Avoid overfitting on the training data.
- E. Apply prompt engineering techniques.

✅ **Answer: A, C**
> Evaluating a foundation model's accuracy by measuring its performance against a predefined benchmark dataset is the standard approach for assessing accuracy in image classification tasks. The other options do not provide an appropriate measure of classification accuracy. An accounting firm wants to 

**Q: A company has built a solution by using generative AI. The solution uses large language models (LLMs) to translate training manuals from English into other languages. The company wants to evaluate the accuracy of the solution by examining the text generated for the manuals. Which model evaluation strategy meets these requirements?**

- A. Bilingual Evaluation Understudy (BLEU)
- B. Root mean squared error (RMSE)
- C. Recall-Oriented Understudy for Gisting Evaluation (ROUGE)
- D. F1 score

✅ **Answer: A**
> The BLEU (Bilingual Evaluation Understudy) score is a common metric used to evaluate the accuracy of machine translation by comparing the generated translation with reference translations. It is specifically designed for translation tasks, whereas the other metrics are not suitable for evaluating tr

**Q: A financial institution is building an AI solution to make loan approval decisions by using a foundation model (FM). For security and audit purposes, the company needs the AI solution's decisions to be explainable. Which factor relates to the explainability of the AI solution's decisions?**

- A. Model complexity
- B. Training time
- C. Number of hyperparameters
- D. Deployment time

✅ **Answer: A**
> Model complexity plays a significant role in the explainability of an AI solution. Simpler models tend to be more explainable because it is easier to understand how they make decisions. For example, linear regression or decision trees are generally easier to interpret compared to more complex models

**Q: A company’s large language model (LLM) is experiencing hallucinations. How can the company decrease hallucinations?**

- A. Set up Agents for Amazon Bedrock to supervise the model training.
- B. Use data pre-processing and remove any data that causes hallucinations.
- C. Decrease the temperature inference parameter for the model.
- D. Use a foundation model (FM) that is trained to not hallucinate.

✅ **Answer: C**
> In the context of large language models (LLMs), the temperature inference parameter controls the randomness of the model's output. Lowering the temperature reduces randomness and makes the model's responses more deterministic and focused on the most likely predictions. By decreasing the temperature,

**Q: An AI practitioner wants to generate more diverse and more creative outputs from a large language model (LLM). How should the AI practitioner adjust the inference parameter?**

- A. Increase the temperature value.
- B. Decrease the Top K value.
- C. Increase the response length.
- D. Decrease the prompt length.

✅ **Answer: A**
> Raising the temperature softens the model’s probability distribution, increasing the chance of sampling lesslikely tokens and thus producing more varied and creative responses. A company has developed custom computer vision models. The company needs a user-friendly interface for data labeling to min

**Q: A law firm wants to build an AI application by using large language models (LLMs). The application will read legal documents and extract key points from the documents. Which solution meets these requirements?**

- A. Build an automatic named entity recognition system.
- B. Create a recommendation engine.
- C. Develop a summarization chatbot.
- D. Develop a multi-language translation system.

✅ **Answer: C**
> A summarization chatbot can effectively read legal documents and generate concise versions that highlight key points. This directly addresses the requirement of extracting essential information, unlike the other options, which focus on different tasks. A company wants to classify human genes into 20

**Q: A company is using a pre-trained large language model (LLM) to build a chatbot for product recommendations. The company needs the LLM outputs to be short and written in a specific language. Which solution will align the LLM response quality with the company's expectations?**

- A. Adjust the prompt.
- B. Choose an LLM of a different size.
- C. Increase the temperature.
- D. Increase the Top K value.

✅ **Answer: A**
> Adjusting the prompt allows you to specify the desired length and language of the LLM's responses, making it suitable for tailoring the output to meet the company's needs. The other options do not directly control response length or language. A company uses Amazon SageMaker for its ML pipeline in a 

**Q: A medical company is customizing a foundation model (FM) for diagnostic purposes. The company needs the model to be transparent and explainable to meet regulatory requirements. Which solution will meet these requirements?**

- A. Configure the security and compliance by using Amazon Inspector.
- B. Generate simple metrics, reports, and examples by using Amazon SageMaker Clarify.
- C. Encrypt and secure training data by using Amazon Macie.
- D. Gather more data. Use Amazon Rekognition to add custom labels to the data.
- A. Auto scaling inference endpoints
- B. Threat detection
- C. Data protection
- D. Cost optimization
- E. Loosely coupled microservices

✅ **Answer: B, C**
> Amazon SageMaker Clarify helps with transparency and explainability by generating metrics, reports, and examples that show how the model makes decisions, which is essential for meeting regulatory requirements. The other options are not directly related to improving the model's transparency or explai

**Q: A company is training a foundation model (FM). The company wants to increase the accuracy of the model up to a specific acceptance level. Which solution will meet these requirements?**

- A. Decrease the batch size.
- B. Increase the epochs.
- C. Decrease the epochs.
- D. Increase the temperature parameter.

✅ **Answer: B**
> Increasing the number of epochs allows the model to train for more iterations, improving its accuracy until the model reaches an optimal level. The other options are either less effective or unrelated to improving accuracy. A company is building a large language model (LLM) question answering chatbo

**Q: A company is building a large language model (LLM) question answering chatbot. The company wants to decrease the number of actions call center employees need to take to respond to customer questions. Which business objective should the company use to evaluate the effect of the LLM chatbot?**

- A. Website engagement rate
- B. Average call duration
- C. Corporate social responsibility
- D. Regulatory compliance

✅ **Answer: B**
> Reducing the average call duration directly indicates how effectively the LLM chatbot is helping call center employees answer customer questions, thus reducing the number of actions needed. The other options are not directly related to the performance of a call center chatbot. Which functionality do

**Q: A company needs to build its own large language model (LLM) based on only the company's private data. The company is concerned about the environmental effect of the training process. Which Amazon EC2 instance type has the LEAST environmental effect when training LLMs?**

- A. Amazon EC2 C series
- B. Amazon EC2 G series
- C. Amazon EC2 P series
- D. Amazon EC2 Trn series

✅ **Answer: D**
> Amazon EC2 Trn series instances (powered by AWS Trainium chips) are designed to provide efficient and environmentally friendly training of large machine learning models. They are optimized for energy efficiency, which reduces the environmental impact of the training process. The other instance types

**Q: An AI practitioner is using a large language model (LLM) to create content for marketing campaigns. The generated content sounds plausible and factual but is incorrect. Which problem is the LLM having?**

- A. Data leakage
- B. Hallucination
- C. Overfitting
- D. Underfitting

✅ **Answer: B**
> Hallucination occurs when a large language model generates content that appears plausible and factual but is incorrect or fabricated. This is a common issue with LLMs. The other options do not describe this particular behavior. An AI practitioner trained a custom model on Amazon Bedrock by using a t

**Q: Which option is a benefit of ongoing pre-training when fine-tuning a foundation model (FM)?**

- A. Helps decrease the model's complexity
- B. Improves model performance over time
- C. Decreases the training time requirement
- D. Optimizes model inference time

✅ **Answer: B**
> Ongoing pre-training helps enhance a foundation model's performance by continuously updating it with new data, thereby improving its ability to generalize and perform well on different tasks. The other options do not directly relate to the benefits of ongoing pre-training. What are tokens in the con

**Q: A company is testing the security of a foundation model (FM). During testing, the company wants to get around the safety features and make harmful content. Which security technique is this an example of?**

- A. Fuzzing training data to find vulnerabilities
- B. Denial of service (DoS)
- C. Penetration testing with authorization
- D. Jailbreak

✅ **Answer: D**
> "Jailbreaking" refers to attempts to bypass or disable the built-in safety features and restrictions of a system, in this case, a foundation model (FM). This technique involves trying to circumvent the safeguards that prevent the model from generating harmful or unsafe content. Jailbreaking is often

**Q: A company wants to use large language models (LLMs) to produce code from natural language code comments. Which LLM feature meets these requirements?**

- A. Text summarization
- B. Text generation
- C. Text completion
- D. Text classification

✅ **Answer: B**
> Text generation is the feature of large language models (LLMs) that enables them to produce text based on a given prompt or input. In this scenario, the input would be natural language code comments, and the LLM would generate code based on those comments. This process involves understanding the con

**Q: A company is introducing a mobile app that helps users learn foreign languages. The app makes text more coherent by calling a large language model (LLM). The company collected a diverse dataset of text and supplemented the dataset with examples of more readable versions. The company wants the LLM output to resemble the provided examples. Which metric should the company use to assess whether the LLM meets these requirements?**

- A. Value of the loss function
- B. Semantic robustness
- C. Recall-Oriented Understudy for Gisting Evaluation (ROUGE) score
- D. Latency of the text generation

✅ **Answer: C**
> ROUGE is a set of metrics that evaluates the quality of summaries by comparing the overlap of n-grams, word sequences, and word pairs between the model output and reference examples. Since the company is working on a language model that improves the coherence of text and wants the output to resemble

**Q: What does an F1 score measure in the context of foundation model (FM) performance?**

- A. Model precision and recall
- B. Model speed in generating responses
- C. Financial cost of operating the model
- D. Energy efficiency of the model’s computations

✅ **Answer: A**
> The F1 score is a metric used to evaluate the performance of a classification model by considering both precision (the proportion of correctly predicted positive cases out of all predicted positives) and recall (the proportion of correctly predicted positive cases out of all actual positives). It is

**Q: Which technique breaks a complex task into smaller subtasks that are sent sequentially to a large language model (LLM)?**

- A. One-shot prompting
- B. Prompt chaining
- C. Tree of thoughts
- D. Retrieval Augmented Generation (RAG)

✅ **Answer: B**
> Prompt chaining involves breaking a complex task into smaller, manageable subtasks and passing them sequentially to a large language model. Each step builds upon the previous one, enabling more structured reasoning and improved task execution. An AI practitioner needs to improve the accuracy of a na

**Q: A company wants to fine-tune a foundation model (FM) to answer questions for a specific domain. The company wants to use instruction-based fine-tuning. How should the company prepare the training data?**

- A. Gather company internal documents and industry-specific materials. Merge the documents and
- B. Collect external company reviews from various online sources. Manually label each review as either
- C. Create pairs of questions and answers that specifically address topics related to the company's industry
- D. Create few-shot prompts to instruct the model to answer only domain knowledge.

✅ **Answer: C**
> Instruction-based fine-tuning requires a dataset of instruction–response examples. By curating question– answer pairs focused on the company’s domain, you teach the model exactly how to interpret domainspecific queries and generate the correct responses during inference. Which ML technique ensures d

**Q: What is the benefit of fine-tuning a foundation model (FM)?**

- A. Fine-tuning reduces the FM's size and complexity and enables slower inference.
- B. Fine-tuning uses specific training data to retrain the FM from scratch to adapt to a specific use case.
- C. Fine-tuning keeps the FM's knowledge up to date by pre-training the FM on more recent data.
- D. Fine-tuning improves the performance of the FM on a specific task by further training the FM on new

✅ **Answer: D**
> By updating the model’s weights with task-relevant examples, fine-tuning sharpens its understanding of domain-specific language and objectives, yielding higher accuracy and relevance on that particular task. A company wants to improve its chatbot's responses to match the company's desired tone. The 

**Q: A company wants to add generative AI functionality to its application by integrating a large language model (LLM). The responses from the LLM must be as deterministic and as stable as possible. Which solution meets these requirements?**

- A. Configure the application to automatically set the temperature parameter to 0 when submitting the prompt to the LLM.
- B. Configure the application to automatically add "make your response deterministic" at the end of the prompt before submitting the prompt to the LLM.
- C. Configure the application to automatically add "make your response deterministic" at the beginning of the prompt before submitting the prompt to the LLM.
- D. Configure the application to automatically set the temperature parameter to 1 when submitting the prompt to the LLM.

✅ **Answer: A**
> The temperature hyperparameter directly controls the randomness of the LLM’s token sampling: setting it to 0 forces greedy decoding, yielding the most likely next token every time and thus fully deterministic, stable outputs. A company needs to select a generative AI model to build an application. T

**Q: Which large language model (LLM) parameter controls the number of possible next words or tokens considered at each step of the text generation process?**

- A. Maximum tokens
- B. Top K
- C. Temperature
- D. Batch size

✅ **Answer: B**
> The Top K parameter limits token sampling at each generation step to the K most probable next tokens. By choosing how many of the highest-probability candidates to consider, Top K directly controls the breadth of options the model evaluates when generating each token. A company is making a chatbot. 

**Q: A company wants to create a chatbot that answers questions about human resources policies. The company is using a large language model (LLM) and has a large digital documentation base. Which technique should the company use to optimize the generated responses?**

- A. Use Retrieval Augmented Generation (RAG).
- B. Use few-shot prompting.
- C. Set the temperature to 1.
- D. Decrease the token size.

✅ **Answer: A**
> RAG lets the chatbot pull in precise, up-to-date passages from your HR documentation at inference time, grounding its answers in the actual policy text and ensuring accuracy without overloading the LLM’s context window. An education company is building a chatbot whose target audience is teenagers. T

**Q: An education company is building a chatbot whose target audience is teenagers. The company is training a custom large language model (LLM). The company wants the chatbot to speak in the target audience's language style by using creative spelling and shortened words. Which metric will assess the LLM's performance?**

- A. F1 score
- B. BERTScore
- C. Recall-Oriented Understudy for Gisting Evaluation (ROUGE)
- D. Bilingual Evaluation Understudy (BLEU) score

✅ **Answer: D**
> BLEU evaluates surface-level n-gram overlap between the LLM’s outputs and reference examples—in this case, targets written in creative spelling and shorthand, making it well suited to measure how closely the model’s style matches the teenager-oriented language. A customer service team is developing 

**Q: A financial services company must ensure that its generative AI-powered chatbot provides factual responses for regulatory compliance. Which solution prevents the underlying foundation model (FM) from hallucinating?**

- A. Use AWS Config to query compliance metadata by using natural language.
- B. Configure Amazon Bedrock Guardrails to evaluate user inputs and model responses.
- C. Use Amazon Fraud Detector to detect potentially fraudulent online activities.
- D. Use AWS Audit Manager to prepare IT audit and compliance reports.

✅ **Answer: B**
> Amazon Bedrock Guardrails allows you to define rules and policies that evaluate and constrain both user inputs and model responses. By configuring guardrails, you can prevent the generative AI model from producing hallucinated or non-factual outputs, ensuring the chatbot adheres to compliance requir

**Q: A company wants to create a chatbot to answer employee questions about company policies. Company policies are updated frequently. The chatbot must reflect the changes in near real time. The company wants to choose a large language model (LLM). Which solution meets these requirements?**

- A. Fine-tune an LLM on the company policy text by using Amazon SageMaker.
- B. Select a foundation model (FM) from Amazon Bedrock to build an application.
- C. Create a Retrieval Augmented Generation (RAG) workflow by using Amazon Bedrock Knowledge
- D. Use Amazon Q Business to build a custom Q App.

✅ **Answer: C**
> A RAG workflow with Amazon Bedrock Knowledge Bases allows the chatbot to access the most recent company policy documents dynamically, ensuring responses reflect policy updates in near real time without the need to retrain or fine-tune the LLM each time content changes. A company is using supervised 

**Q: A company is using supervised learning to train an AI model on a small labeled dataset that is specific to a target task. Which step of the foundation model (FM) lifecycle does this describe?**

- A. Fine-tuning
- B. Data selection
- C. Pre-training
- D. Evaluation

✅ **Answer: A**
> Fine-tuning is the process of training a pre-existing foundation model on a smaller, labeled dataset that is specific to a target task, allowing the model to adapt to the company's requirements. A company is introducing a new feature for its application. The feature will refine the style of output m

**Q: A company wants to label training datasets by using human feedback to fine-tune a foundation model (FM). The company does not want to develop labeling applications or manage a labeling workforce. Which AWS service or feature meets these requirements?**

- A. Amazon SageMaker Data Wrangler
- B. Amazon SageMaker Ground Truth Plus
- C. Amazon Transcribe
- D. Amazon Macie

✅ **Answer: B**
> Amazon SageMaker Ground Truth Plus provides managed data labeling services, allowing you to label datasets using human feedback without developing labeling applications or managing a labeling workforce. An online media streaming company wants to give its customers the ability to perform natural lang

**Q: A company is evaluating several large language models (LLMs) for a text summarization task. The company needs to select a metric to evaluate the quality of the summaries that the LLMs generate. Which metric will meet this requirement?**

- A. Recall
- B. Area under the ROC curve (AUC)
- C. Recall-Oriented Understudy for Gisting Evaluation (ROUGE)
- D. Mean squared error (MSE)

✅ **Answer: C**
> The ROUGE metric is widely used to evaluate the quality of summaries generated by language models, as it measures the overlap between the generated summary and reference summaries in terms of recall, precision, and F1-score for n-grams and sequences. A research group wants to test different generati

**Q: A company is using large language models (LLMs) to develop online tutoring applications. The company needs to apply configurable safeguards to the LLMs. These safeguards must ensure that the LLMs follow standard safety rules when creating applications. Which solution will meet these requirements with the LEAST effort?**

- A. Amazon Bedrock playgrounds
- B. Amazon SageMaker Clarify
- C. Amazon Bedrock Guardrails
- D. Amazon SageMaker Jumpstart

✅ **Answer: C**
> Amazon Bedrock Guardrails provide configurable safeguards that enforce standard safety rules on large language models (LLMs) with minimal effort, making it easy to ensure safe and compliant AI application development. A company is exploring Amazon Nova models in Amazon Bedrock. The company needs a m

**Q: An AI practitioner notices a large language model (LLM) is generating different responses for the same input across multiple invocations. Which risk of AI does this describe?**

- A. Hallucinations
- B. Nondeterminism
- C. Accuracy
- D. Multimodality

✅ **Answer: B**
> Nondeterminism refers to the property where a large language model generates different responses for the same input due to inherent randomness or stochasticity in the generation process. This can lead to varying outputs on multiple invocations with identical inputs. A company is building a generativ

**Q: An AI practitioner wants to use a foundation model (FM) to design a search application. The search application must handle queries that have text and images. Which type of FM should the AI practitioner use to power the search application?**

- A. Multi-modal embedding model
- B. Text embedding model
- C. Multi-modal generation model
- D. Image generation model

✅ **Answer: A**
> A multi-modal embedding model can handle both text and image queries by embedding them into a shared space, enabling the search application to process and relate different data types. The other options are not suitable for handling both text and image inputs effectively. A company uses a foundation 

**Q: A company wants to make a chatbot to help customers. The chatbot will help solve technical problems without human intervention. The company chose a foundation model (FM) for the chatbot. The chatbot needs to produce responses that adhere to company tone. Which solution meets these requirements?**

- A. Set a low limit on the number of tokens the FM can produce.
- B. Use batch inferencing to process detailed responses.
- C. Experiment and refine the prompt until the FM produces the desired responses.
- D. Define a higher number for the temperature parameter.

✅ **Answer: C**
> Experimenting and refining the prompt allows you to guide the FM to produce responses that align with the company's desired tone. This approach helps to shape the behavior of the chatbot. The other options do not directly ensure adherence to company tone. A company wants to use a large language mode

**Q: Which AWS service or feature can help an AI development team quickly deploy and consume a foundation model (FM) within the team's VPC?**

- A. Amazon Personalize
- B. Amazon SageMaker JumpStart
- C. PartyRock, an Amazon Bedrock Playground
- D. Amazon SageMaker endpoints

✅ **Answer: B**
> Amazon SageMaker JumpStart provides pre-built models, including foundation models, that can be quickly deployed and consumed within a VPC, helping teams get started faster. The other options are not designed for deploying foundation models in this context. How can companies use large language models

**Q: Which strategy will determine if a foundation model (FM) effectively meets business objectives?**

- A. Evaluate the model's performance on benchmark datasets.
- B. Analyze the model's architecture and hyperparameters.
- C. Assess the model's alignment with specific use cases.
- D. Measure the computational resources required for model deployment.

✅ **Answer: C**
> To determine if a foundation model (FM) effectively meets business objectives, the key is to assess how well the model aligns with the specific use cases or business goals it is intended to address. This involves evaluating whether the model can provide meaningful and accurate outputs relevant to th

**Q: Which AWS service makes foundation models (FMs) available to help users build and scale generative AI applications?**

- A. Amazon Q Developer
- B. Amazon Bedrock
- C. Amazon Kendra
- D. Amazon Comprehend

✅ **Answer: B**
> Amazon Bedrock is an AWS service that allows users to build and scale generative AI applications using foundation models (FMs) without the need to manage infrastructure. It provides access to pre-trained models from AWS and third-party providers, enabling developers to integrate generative AI capabi

**Q: A company wants to keep its foundation model (FM) relevant by using the most recent data. The company wants to implement a model training strategy that includes regular updates to the FM. Which solution meets these requirements?**

- A. Batch learning
- B. Continuous pre-training
- C. Static training
- D. Latent training

✅ **Answer: B**
> Continuous pre-training keeps a foundation model “always learning” by periodically (or even continuously) ingesting the latest data and updating its weights. This approach ensures the model stays current without having to start training from scratch every time new data arrives, unlike static or stri

**Q: A company’s employees provide product descriptions and recommendations to customers when customers call the customer service center. These recommendations are based on where the customers are located. The company wants to use foundation models (FMs) to automate this process. Which AWS service meets these requirements?**

- A. Amazon Macie
- B. Amazon Transcribe
- C. Amazon Bedrock
- D. Amazon Textract

✅ **Answer: C**
> Amazon Bedrock enables companies to use foundation models (FMs) to build and automate tasks like generating product descriptions and recommendations. It allows the integration of pre-trained FMs into applications without managing infrastructure, making it an ideal choice for automating customer serv

**Q: What is tokenization used for in natural language processing (NLP)?**

- A. To encrypt text data
- B. To compress text files
- C. To break text into smaller units for processing
- D. To translate text between languages

✅ **Answer: C**
> Tokenization is the process of dividing text into smaller units, such as words, subwords, or characters, which can then be analyzed or processed by NLP models. It is a foundational step in preparing text data for machine learning. Which option is a characteristic of transformer-based language models

**Q: Which option is a characteristic of transformer-based language models?**

- A. Transformer-based language models use convolutional layers to apply filters across an input to capture local patterns through filtered views.
- B. Transformer-based language models can process only text data.
- C. Transformer-based language models use self-attention mechanisms to capture contextual relationships.
- D. Transformer-based language models process data sequences one element at a time in cyclic iterations.

✅ **Answer: C**
> A key characteristic of transformer models is their use of self-attention mechanisms, which allow the model to weigh the importance of different words in a sequence relative to each other, enabling a deep understanding of context and meaning across the entire input. A financial company is using AI s

**Q: Which metric is used to evaluate the performance of foundation models (FMs) for text summarization tasks?**

- A. F1 score
- B. Bilingual Evaluation Understudy (BLEU) score
- C. Accuracy
- D. Mean squared error (MSE)

✅ **Answer: A**
> Text summarization quality is most commonly assessed using ROUGE metrics, which report recall, precision, and an F1-score that balances the two. The ROUGE-F1 (often simply called the F1 score in this context) measures how well the model’s summary overlaps with reference summaries, making it the stan

**Q: Which term refers to the instructions given to foundation models (FMs) so that the FMs provide a more accurate response to a question?**

- A. Prompt
- B. Direction
- C. Dialog
- D. Translation

✅ **Answer: A**
> A prompt is the input instruction or query you provide to a foundation model to guide its response, ensuring the model understands the task and delivers a more accurate answer. A retail company wants to build an ML model to recommend products to customers. The company wants to build the model based 

**Q: A company wants to control employee access to publicly available foundation models (FMs). Which solution meets these requirements?**

- A. Analyze cost and usage reports in AWS Cost Explorer.
- B. Download AWS security and compliance documents from AWS Artifact.
- C. Configure Amazon SageMaker JumpStart to restrict discoverable FMs.
- D. Build a hybrid search solution by using Amazon OpenSearch Service.

✅ **Answer: C**
> SageMaker JumpStartlets you curate which publicly available foundation models appear inyour account’s model catalog. By using JumpStart’s employees from discovering or deploying any FMs you haven’t explicitly allowed. A company has set up a translation tool to help its customer service team handle i

**Q: A financial company has offices in different countries worldwide. The company requires that all API calls between generative AI applications and foundation models (FM) must not travel across the public internet. Which AWS service should the company use?**

- A. AWS PrivateLink
- B. Amazon Q
- C. Amazon CloudFront
- D. AWS CloudTrail

✅ **Answer: A**
> AWS PrivateLink provides secure, private connectivity between VPCs and AWS services, ensuring that API calls do not traverse the public internet. This meets the requirement for private communication between generative AI applications and foundation models across global offices. An ecommerce company 

**Q: A company is building a generative AI tool. The company will use internal documents to customize a foundation model (FM). Which approach will meet this requirement?**

- A. Classification
- B. Continued pre-training
- C. Distillation
- D. Regression

✅ **Answer: B**
> Continued pre-training involves further training a foundation model (FM) on internal documents, allowing the model to better understand and generate content specific to the company's context and requirements. This approach customizes the FM using the company’s own data. A company is monitoring a pre

**Q: What is a hallucination in the context of generative AI?**

- A. A visual output produced by the model
- B. A type of model architecture
- C. An incorrect or fabricated output presented as fact
- D. A method of model training

✅ **Answer: C**
> A hallucination is an output that is incorrect but presented as factual by the generative model. Which AWS service is designed specifically for developing generative AI applications?

**Q: What is a foundation model in generative AI?**

- A. A model that can only generate text
- B. A large, pre-trained model that can be adapted for various tasks
- C. A model specifically designed for image generation
- D. A model that requires no training data

✅ **Answer: B**
> A foundation model is a large-scale, pre-trained model trained on vast amounts of data. It can be adapted or fine-tuned for many different downstream tasks such as text generation, summarization, question answering, or image generation. These models serve as a base upon which specialized AI applicat

**Q: Which of the following is NOT a stage in the foundation model lifecycle?**

- A. Data selection
- B. Pre-training
- C. Deployment
- D. Marketing

✅ **Answer: D**
> The foundation model lifecycle typically includes data selection, pre-training, fine-tuning or customization, evaluation, and deployment. Marketing is a business activity and not part of the technical lifecycle of developing and managing a foundation model. What is the primary advantage of using AWS


## 🔴 ML Concepts

**Q: A company is developing a mobile ML app that uses a phone's camera to diagnose and treat insect bites. The company wants to train an image classification model by using a diverse dataset of insect bite photos from different genders, ethnicities, and geographic locations around the world. Which principle of responsible AI does the company demonstrate in this scenario?**

- A. Fairness
- B. Explainability
- C. Governance
- D. Transparency

✅ **Answer: A**
> The company is actively seeking to ensure that the image classification model is trained on a diverse dataset that includes insect bite photos from various genders, ethnicities, and geographic locations. This reflects the fairness principle of responsible AI, which emphasizes creating models that ma

**Q: Which option is an example of unsupervised learning?**

- A. A model that groups customers based on their purchase history
- B. A model that classifies images as dogs or cats
- C. A model that predicts a house’s price based on various features
- D. A model that learns to play chess by using trial and error

✅ **Answer: A**
> Grouping customers based on purchase history is an example of unsupervised learning, where the model discovers patterns or clusters in the data without using labeled outputs. A company is evaluating several large language models (LLMs) for a text summarization task. The company needs to select a met

**Q: Which of the following is an example of unsupervised learning?**

- A. Spam detection
- B. Image classification
- C. Clustering customer segments
- D. Predicting house prices

✅ **Answer: C**
> Clustering is unsupervised learning because no labels guide the grouping process. What is the main difference between batch inferencing and real-time inferencing?

**Q: A company has built an image classification model to predict plant diseases from photos of plant leaves. The company wants to evaluate how many images the model classified correctly. Which evaluation metric should the company use to measure the model's performance?**

- A. R-squared score
- B. Accuracy
- C. Root mean squared error (RMSE)
- D. Learning rate

✅ **Answer: B**
> Accuracy measures how many images were correctly classified out of the total images, making it the appropriate metric for evaluating the performance of an image classification model. The other metrics are either not suitable for classification tasks or not used for performance evaluation. A company 

**Q: A company has developed an ML model for image classification. The company wants to deploy the model to production so that a web application can use the model. The company needs to implement a solution to host the model and serve predictions without managing any of the underlying infrastructure. Which solution will meet these requirements?**

- A. Use Amazon SageMaker Serverless Inference to deploy the model.
- B. Use Amazon CloudFront to deploy the model.
- C. Use Amazon API Gateway to host the model and serve predictions.
- D. Use AWS Batch to host the model and serve predictions.

✅ **Answer: A**
> Amazon SageMaker Serverless Inference allows the company to deploy the ML model without managing any underlying infrastructure, making it suitable for hosting the model and serving predictions. The other options do not directly provide serverless model deployment capabilities. An AI company periodic

**Q: An AI practitioner wants to predict the classification of flowers based on petal length, petal width, sepal length, and sepal width. Which algorithm meets these requirements?**

- A. K-nearest neighbors (k-NN)
- B. K-mean
- C. Autoregressive Integrated Moving Average (ARIMA)
- D. Linear regression

✅ **Answer: A**
> K-nearest neighbors (k-NN) is a supervised learning algorithm used for classification tasks. It works by classifying a data point based on how its features (such as petal length, petal width, sepal length, and sepal width in this case) are similar to the data points in the training set. For this pro

**Q: A company is developing an ML model to predict customer churn. Which evaluation metric will assess the model's performance on a binary classification task such as predicting churn?**

- A. F1 score
- B. Mean squared error (MSE)
- C. R-squared
- D. Time used to train the model

✅ **Answer: A**
> For binary classification tasks like churn prediction, the F1 score balances precision and recall into a single metric, making it ideal for evaluating how well the model identifies churners without over- or under-predicting. An AI practitioner is evaluating the performance of an Amazon SageMaker mod


## ⚪ Evaluation Metrics

**Q: A company has installed a security camera. The company uses an ML model to evaluate the security camera footage for potential thefts. The company has discovered that the model disproportionately flags people who are members of a specific ethnic group. Which type of bias is affecting the model output?**

- A. Measurement bias
- B. Sampling bias
- C. Observer bias
- D. Confirmation bias

✅ **Answer: B**
> Sampling bias occurs when the training data is not representative of the overall population, leading to disproportionate flagging of specific groups. In this case, the model may have been trained on biased data that did not adequately represent all ethnic groups, resulting in skewed predictions. The

**Q: A company is building a solution to generate images for protective eyewear. The solution must have high accuracy and must minimize the risk of incorrect annotations. Which solution will meet these requirements?**

- A. Human-in-the-loop validation by using Amazon SageMaker Ground Truth Plus
- B. Data augmentation by using an Amazon Bedrock knowledge base
- C. Image recognition by using Amazon Rekognition
- D. Data summarization by using Amazon QuickSight Q

✅ **Answer: A**
> Human-in-the-loop validation ensures high accuracy by involving human reviewers to verify and correct annotations, minimizing the risk of errors in the generated images. The other options are not directly relevant for ensuring annotation accuracy in image generation. A company wants to create a chat

**Q: An AI company periodically evaluates its systems and processes with the help of independent software vendors (ISVs). The company needs to receive email message notifications when an ISV's compliance reports become available. Which AWS service can the company use to meet this requirement?**

- A. AWS Audit Manager
- B. AWS Artifact
- C. AWS Trusted Advisor
- D. AWS Data Exchange

✅ **Answer: B**
> AWS Artifact provides access to compliance reports, including those from independent software vendors (ISVs). The company can use AWS Artifact to receive notifications when new compliance reports are available. The other services are not used for accessing and notifying about compliance reports. A c

**Q: A food service company wants to develop an ML model to help decrease daily food waste and increase sales revenue. The company needs to continuously improve the model's accuracy. Which solution meets these requirements?**

- A. Use Amazon SageMaker and iterate with newer data.
- B. Use Amazon Personalize and iterate with historical data.
- C. Use Amazon CloudWatch to analyze customer orders.
- D. Use Amazon Rekognition to optimize the model.

✅ **Answer: A**
> To continuously improve the accuracy of the machine learning model, Amazon SageMaker is the appropriate solution. SageMaker allows for efficient model training, deployment, and iteration. The company can use SageMaker to retrain the model regularly with newer data to account for changes in customer 

**Q: An AI practitioner needs to improve the accuracy of a natural language generation model. The model uses rapidly changing inventory data. Which technique will improve the model's accuracy?**

- A. Transfer learning
- B. Federated learning
- C. Retrieval Augmented Generation (RAG)
- D. One-shot prompting

✅ **Answer: C**
> RAG enhances a language model by fetching up-to-date, domain-specific data (e.g., current inventory) at inference time and conditioning the generation on those facts, ensuring the output reflects the latest information and improving accuracy without retraining the core model. A company wants to coll

**Q: In which stage of the generative AI model lifecycle are tests performed to examine the model's accuracy?**

- A. Deployment
- B. Data selection
- C. Fine-tuning
- D. Evaluation

✅ **Answer: D**
> The evaluation stage is when you run tests and benchmarks, such as accuracy, precision, and other performance metrics, to measure how well the generative AI model performs on hold-out or validation data before moving on to deployment. Which statement correctly describes embeddings in generative AI?

**Q: A company has developed a generative AI model for customer segmentation. The model has been deployed in the company's production environment for a long time. The company recently noticed some inconsistency in the model's responses. The company wants to evaluate model bias and drift. Which AWS service or feature meets these requirements?**

- A. Amazon SageMaker Model Monitor
- B. Amazon SageMaker Clarify
- C. Amazon SageMaker Model Cards
- D. Amazon SageMaker Feature Store

✅ **Answer: A**
> SageMaker Model Monitor continuously collects inference and ground-truth data to automatically detect data drift, concept drift, and bias shifts in production models. By configuring baseline metrics and thresholds, the company can track inconsistencies in responses over time and receive alerts whene


## 🟤 Responsible AI & Security

**Q: A company makes forecasts each quarter to decide how to optimize operations to meet expected demand. The company uses ML models to make these forecasts. An AI practitioner is writing a report about the trained ML models to provide transparency and explainability to company stakeholders. What should the AI practitioner include in the report to meet the transparency and explainability requirements?**

- A. Code for model training
- B. Partial dependence plots (PDPs)
- C. Sample data for training
- D. Model convergence tables

✅ **Answer: B**
> Partial Dependence Plots (PDPs) are a powerful tool for understanding and explaining how the features in a machine learning model impact predictions. They are often used to meet transparency and explainability requirements for stakeholders. Let's go over why this is the correct choice, along with wh

**Q: An AI practitioner is building an ML model. The AI practitioner wants to provide model transparency and explainability to stakeholders. Which solution will meet these requirements?**

- A. Present the model Shapley values.
- B. Provide the model accuracy measure.
- C. Provide the model confusion matrix.
- D. Provide a secure model inference endpoint.

✅ **Answer: A**
> Presenting the model Shapley values provides transparency and explainability by showing how each feature contributes to individual predictions, helping stakeholders understand the reasoning behind the model’s outputs. A company is developing an ML application. The application must automatically grou

**Q: A company is using the Generative AI Security Scoping Matrix to assess security responsibilities for its solutions. The company has identified four different solution scopes based on the matrix. Which solution scope gives the company the MOST ownership of security responsibilities?**

- A. Using a third-party enterprise application that has embedded generative AI features.
- B. Building an application by using an existing third-party generative AI foundation model (FM).
- C. Refining an existing third-party generative AI foundation model (FM) by fine-tuning the model by using data specific to the business.
- D. Building and training a generative AI model from scratch by using specific data that a customer owns.

✅ **Answer: D**
> Building and training a generative AI model from scratch gives the company the most ownership of security responsibilities, as it involves full control over data, training, deployment, and security measures. The other options involve varying levels of dependency on third-party tools and services, wh

**Q: An AI practitioner is building a model to generate images of humans in various professions. The AI practitioner discovered that the input data is biased and that specific attributes affect the image generation and create bias in the model. Which technique will solve the problem?**

- A. Data augmentation for imbalanced classes
- B. Model monitoring for class distribution
- C. Retrieval Augmented Generation (RAG)
- D. Watermark detection for images

✅ **Answer: A**
> Data augmentation forimbalanced classes helps address bias by creating a more balanced dataset, ensuring that different attributes The other options do not directly address data A company is using an Amazon Titan foundation model (FM) in Amazon Bedrock. The company needs to supplement the model by u

**Q: A large retail bank wants to develop an ML system to help the risk management team decide on loan allocations for different demographics. What must the bank do to develop an unbiased ML model?**

- A. Reduce the size of the training dataset.
- B. Ensure that the ML model predictions are consistent with historical results.
- C. Create a different ML model for each demographic group.
- D. Measure class imbalance on the training dataset. Adapt the training process accordingly.

✅ **Answer: D**
> In machine learning, class imbalance occurs when certain classes are underrepresented in the training dataset, leading to biased model predictions. To develop an unbiased model, it's crucial to assess the class distribution and adjust the training process to address any imbalances. This can be achie

**Q: A company is developing an ML model to make loan approvals. The company must implement a solution to detect bias in the model. The company must also be able to explain the model's predictions. Which solution will meet these requirements?**

- A. Amazon SageMaker Clarify
- B. Amazon SageMaker Data Wrangler
- C. Amazon SageMaker Model Cards
- D. AWS AI Service Cards

✅ **Answer: A**
> Amazon SageMaker Clarify is a tool that helps detect bias in machine learning models and provides explainability for model predictions. It allows users to understand the factors influencing a model's predictions and assess whether the model is fair across different demographic groups. This is exactl

**Q: Which phase of the ML lifecycle determines compliance and regulatory requirements?**

- A. Feature engineering
- B. Model training
- C. Data collection
- D. Business goal identification

✅ **Answer: C**
> The data collection phase of the ML lifecycle is the most relevant for determining compliance and regulatory requirements. During this phase, organizations must ensure that the data being collected and used for training the model complies with legal and regulatory standards, such as data privacy law

**Q: Which technique can a company use to lower bias and toxicity in generative AI applications during the postprocessing ML lifecycle?**

- A. Human-in-the-loop
- B. Data augmentation
- C. Feature engineering
- D. Adversarial training

✅ **Answer: A**
> Human-in-the-loop (HITL) is a technique where human oversight is involved in the decision-making process of AI systems. In the context of generative AI applications, HITL can be used during the postprocessing phase to identify and mitigate biases or toxic outputs. Humans can review and intervene whe

**Q: A hospital is developing an AI system to assist doctors in diagnosing diseases based on patient records and medical images. To comply with regulations, the sensitive patient data must not leave the country the data is located in. Which data governance strategy will ensure compliance and protect patient privacy?**

- A. Data residency
- B. Data quality
- C. Data discoverability
- D. Data enrichment

✅ **Answer: A**
> Data residency refers to the practice of ensuring that data is stored and processed within a specific geographical location to comply with regulations or policies. In this scenario, where sensitive patient data must not leave the country it originates from, implementing a data residency strategy ens

**Q: A company built an AI-powered resume screening system. The company used a large dataset to train the model. The dataset contained resumes that were not representative of all demographics. Which core dimension of responsible AI does this scenario present?**

- A. Fairness
- B. Explainability
- C. Privacy and security
- D. Transparency
- A. AWS Audit Manager
- B. AWS Config
- C. Amazon Inspector
- D. Amazon CloudWatch
- E. AWS CloudTrail

✅ **Answer: A, B**
> The scenario describes a dataset that is not representative of all demographics, which can lead to biased model predictions. This directly relates to fairness, a core dimension of responsible AI that ensures AI systems make unbiased and equitable decisions across different demographic groups. Addres

**Q: A company is deploying AI/ML models by using AWS services. The company wants to offer transparency into the models’ decision-making processes and provide explanations for the model outputs. Which AWS service or feature meets these requirements?**

- A. Amazon SageMaker Model Cards
- B. Amazon Rekognition
- C. Amazon Comprehend
- D. Amazon Lex

✅ **Answer: A**
> Amazon SageMaker Model Cards help provide transparency into AI/ML models by documenting key details such as model purpose, training data, performance metrics, and limitations. This documentation enables organizations to explain model outputs and decision-making processes, ensuring accountability and

**Q: A financial company is using AI systems to obtain customer credit scores as part of the loan application process. The company wants to expand to a new market in a different geographic area. The company must ensure that it can operate in that geographic area. Which compliance laws should the company review?**

- A. Local health data protection laws
- B. Local payment card data protection laws
- C. Local education privacy laws
- D. Local algorithm accountability laws
- A. Hate
- B. Politics
- C. Violence
- D. Gambling

✅ **Answer: AC**
> When deploying AI systems that affect individuals, such as credit scoring, companies must comply with local algorithm accountability laws. These laws regulate the fairness, transparency, and impact of automated decision-making, ensuring ethical use of AI in new geographic regions. A company uses Ama

**Q: Which ML technique ensures data compliance and privacy when training AI models on AWS?**

- A. Reinforcement learning
- B. Transfer learning
- C. Federated learning
- D. Unsupervised learning

✅ **Answer: C**
> Federated learning lets you train a global model across multiple data holders (for example, different AWS accounts or edge devices) without moving raw data to a central location. Each participant trains locally on its own private dataset and only shares model updates, preserving data privacy and ens

**Q: A medical company wants to modernize its onsite information processing application. The company wants to use generative AI to respond to medical questions from patients.     Which AWS service should the company use to ensure responsible AI for the application?**

- A. Guardrails for Amazon Bedrock
- B. Amazon Inspector
- C. Amazon Rekognition
- D. AWS Trusted Advisor

✅ **Answer: A**
> Guardrails for Amazon Bedrock let you define and enforce safety, compliance, and bias controls on generative AI workloads. By embedding these guardrails into your application, you can ensure that patientfacing responses meet medical accuracy, privacy, and regulatory requirements without having to bu

**Q: A retail company wants to build an ML model to recommend products to customers. The company wants to build the model based on responsible practices. Which practice should the company apply when collecting data to decrease model bias?**

- A. Use data from
- B. Collect data from customers
- C. Ensure that the data is
- D. Ensure that the data is from a

✅ **Answer: C**
> By gathering training data that reflects the full spectrum of your customer population - across demographics, behaviors, and preferences - you reduce skew toward any one subgroup and help the recommender treat all users equitably. A company is developing an ML model to predict customer churn. Which 

**Q: A company is using AI to improve its services. The company needs to ensure that the AI system is fair and explainable. The company wants to require training for members of the AI system development team. Which training will meet these requirements?**

- A. Training on advanced coding skills
- B. Training on data privacy and encryption protocols
- C. Training on bias awareness and responsible AI
- D. Training on advanced ML algorithms

✅ **Answer: C**
> Training on bias awareness and responsible AI equips the development team with the knowledge and practices necessary to ensure that AI systems are fair, unbiased, and explainable, which aligns with the company’s requirements. A company has an ML model. The company wants to know how the model makes p

**Q: A company has developed an ML model to approve or reject loan applications. The model's decision-making process must be transparent and explainable to comply with regulatory requirements. The company must document the decision-making process for audit purposes. Which solution will meet these requirements?**

- A. Amazon Textract
- B. Amazon SageMaker Model Card
- C. AWS Cloud Formation
- D. Amazon Comprehend
- A. Providing clear context and instructions
- B. Using as many words as possible
- C. Including relevant examples when helpful
- D. Always using technical jargon
- E. Making prompts as vague as possible

✅ **Answer: A, C**
> Amazon SageMaker Model Card enables you to document a model’s decision-making process, including transparency and explainability details, which helps meet regulatory and audit requirements for AI-driven decisions such as loan approvals. Which considerations are important when designing prompts for g


## 🔶 AWS AI Services

**Q: A company wants to use generative AI to increase developer productivity and software development. The company wants to use Amazon Q Developer. What can Amazon Q Developer do to help the company meet these requirements?**

- A. Create software snippets, reference tracking, and open source license tracking.
- B. Run an application without provisioning or managing servers.
- C. Enable voice commands for coding and providing natural language search.
- D. Convert audio files to text documents by using ML models.

✅ **Answer: A**
> Amazon Q Developer is designed to assist developers by generating software snippets, tracking references, and managing open source licenses, which aligns with the company's goal of increasing productivity in software development. The other options do not match the intended use of Amazon Q Developer.

**Q: An ecommerce company receives multiple gigabytes of customer data daily. The company uses the data to train an ML model to forecast future product demand. The company needs a solution to perform inferences once each day. Which inference type meets these requirements?**

- A. Batch inference
- B. Asynchronous inference
- C. Real-time inference
- D. Serverless inference

✅ **Answer: A**
> Batch inference is designed for high-volume, scheduled predictions: you can point it at the day’s gigabytes of data, run a job once daily, and generate all forecasts in one go without needing a persistent endpoint. A company has developed a generative AI model for customer segmentation. The model ha

**Q: What is the primary purpose of Amazon Q for Business?**

- A. To train custom ML models
- B. To provide AI-powered business intelligence and assistance
- C. To store large datasets
- D. To monitor infrastructure
- A. Vector similarity search with k-NN
- B. Website hosting
- C. Vector database functionality
- D. Email processing
- E. Log analysis

✅ **Answer: A, C**
>  Amazon Q for Business is an enterprise-grade, generative AI-powered assistant specifically designed for business use. It integrates with enterprise systems, applications, and data repositories to provide contextual assistance to employees. Key capabilities include: answering questions about company


## 🔷 Other Important Topics

**Q: A company wants to use language models to create an application for inference on edge devices. The inference must have the lowest latency possible. Which solution will meet these requirements?**

- A. Deploy optimized small language models (SLMs) on edge devices.
- B. Deploy optimized large language models (LLMs) on edge devices.
- C. Incorporate a centralized small language model (SLM) API for asynchronous communication with edge
- D. Incorporate a centralized large language model (LLM) API for asynchronous communication with edge

✅ **Answer: A**
> Deploying optimized small language models (SLMs) directly on edge devices provides low latency for inference since the computation happens locally, avoiding the delays associated with network communication. The other options either increase latency or are less suitable for edge deployment. A company

**Q: A healthcare company wants to analyze patient data. The data was gathered over the previous year to detect patterns in disease outbreaks. The company needs to create a trend analysis report for each month to present to public health officials. The company must provide insights into patient data from the most recent month of the current year. Which inference method will meet these requirements MOST cost-effectively?**

- A. Real-time inference
- B. Batch transform
- C. Serverless inference
- D. Asynchronous inference

✅ **Answer: B**
> Batch transform is the most cost-effective inference method for analyzing large amounts of data collected over a period (such as monthly patient data). It allows you to process and generate reports on all historical data in batches, rather than incurring the higher costs of real-time or serverless i

**Q: A company deployed an AI/ML solution to help customer service agents respond to frequently asked questions. The questions can change over time. The company wants to give customer service agents the ability to ask questions and receive automatically generated answers to common customer questions.  Which strategy will meet these requirements MOST cost-effectively?**

- A. Fine-tune the model regularly.
- B. Train the model by using context data.
- C. Pre-train and benchmark the model by using context data.
- D. Use Retrieval Augmented Generation (RAG) with prompt engineering techniques.

✅ **Answer: D**
> Retrieval Augmented Generation (RAG) is a cost-effective approach that enhances AI-generated responses by retrieving relevant information from external knowledge sources. Instead of fine-tuning or re-training a model, RAG dynamically pulls the most recent and relevant data at query time. This is par

**Q: A company is developing an editorial assistant application that uses generative AI. During the pilot phase, usage is low and application performance is not a concern. The company cannot predict application usage after the application is fully deployed and wants to minimize application costs. Which solution will meet these requirements?**

- A. Use GPU-powered Amazon EC2 instances.
- B. Use Amazon Bedrock with Provisioned Throughput.
- C. Use Amazon Bedrock with On-Demand Throughput.
- D. Use Amazon SageMaker JumpStart.

✅ **Answer: C**
> On-Demand Throughput in Bedrock charges only for the inference calls you actually make, with no upfront capacity commitment. This lets you start with minimal pilot usage and elastically handle unpredictable future load while keeping costs as low as possible. A company deployed a Retrieval Augmented 

**Q: A healthcare company is building an AI solution to predict patient readmission within 30 days of patient discharge. The company has trained a model on historical patient data including medical history, demographics, and treatment specifications, to provide readmission predictions in real time. Which task describes AI model inference in this scenario?**

- A. Gather historical patient readmission data.
- B. Use appropriate metrics and assess model performance.
- C. Use data to identify patient patterns and correlations.
- D. Use a trained model to predict patient readmission.

✅ **Answer: D**
> Model inference refers to the process of applying a trained model to new data—in this case, using the trained model to make real-time predictions about whether a patient will be readmitted within 30 days of discharge. A financial company wants to build workflows for human review of ML predictions. T

**Q: A company wants to learn about generative AI applications in an experimental environment.   Which solution will meet this requirement MOST cost-effectively?**

- A. Amazon Q Developer
- B. Amazon SageMaker JumpStart
- C. Amazon Bedrock PartyRock
- D. Amazon Q Business

✅ **Answer: C**
> Amazon Bedrock PartyRock provides a highly cost-effective and experimental environment for learning about generative AI applications, allowing users to quickly build, test, and iterate on AI apps without incurring significant costs. A company needs to collect a large dataset to train an AI assistant

**Q: A company deployed a model to production. After 4 months, the model inference quality degraded. The company wants to receive a notification if the model inference quality degrades. The company also wants to ensure that the problem does not happen again. Which solution will meet these requirements?**

- A. Retrain the model. Monitor model drift by using Amazon SageMaker Clarify.
- B. Retrain the model. Monitor model drift by using Amazon SageMaker Model Monitor.
- C. Build a new model. Monitor model drift by using Amazon SageMaker Feature Store.
- D. Build a new model. Monitor model drift by using Amazon SageMaker JumpStart.

✅ **Answer: B**
> Amazon SageMaker Model Monitor enables continuous monitoring of model inference quality and detects data/model drift in production. Setting up notifications ensures the company is alerted if quality degrades again, allowing timely intervention and retraining as needed. Which option is an example of 

**Q: What does inference refer to in the context of AI?**

- A. The process of creating new AI algorithms
- B. The use of a trained model to make predictions or decisions on unseen data
- C. The process of combining multiple AI models into one model
- D. The method of collecting training data for AI systems

✅ **Answer: B**
> Inference in AI refers to applying a trained model to new, unseen data to generate predictions or decisions, leveraging the patterns learned during training. A company wants to build an AI assistant to provide responses to user queries. The AI assistant must evaluate specific data sources, query ext

**Q: A company acquires International Organization for Standardization (ISO) accreditation to manage AI risks and to use AI responsibly. What does this accreditation reflect about the company?**

- A. All members of the company are ISO certified.
- B. All AI systems that the company uses are ISO certified.
- C. All AI application team members are ISO certified.
- D. The company’s development framework is ISO certified.

✅ **Answer: D**
> ISO accreditation for managing AI risks means that the company’s development processes, controls, and frameworks for AI are certified to meet ISO standards. It does not certify individual employees or AI systems, but rather the organizational framework and practices. A company is developing an ML mo

**Q: What is the primary purpose of model monitoring in production?**

- A. To train new models
- B. To collect more data
- C. To detect issues like model drift or data drift
- D. To perform feature engineering

✅ **Answer: C**
> Model monitoring detects shifts in data or model performance after deployment. Which of the following is NOT a typical use case for AI/ML?
