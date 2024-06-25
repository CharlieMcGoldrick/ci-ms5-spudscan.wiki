## Interview with the Operations Manager of Green Fields Potato Farm
### Interview conducted on 20th June 2024

1. What prompted your company to seek a software solution?
_At Green Fields Potato Farm, we face ongoing challenges with early blight and late blight diseases impacting our potato crops. These diseases severely affect both yield and quality. We believe that a Machine Learning-based image classifier can help us quickly and accurately identify the health status of potato leaves. Given the scale of our operations, an automated solution would be significantly more effective than manual inspections._

2. Do you have the necessary data for training the model, and what kind of data is it?
_Yes, we have a considerable amount of data available. Our team has gathered high-resolution images of potato leaves, including those that are healthy as well as those affected by early blight and late blight. We have a dataset of over 2,000 organized images ready for model training._

3. What inputs and outputs are expected for this project?
_The system will primarily take images of potato leaves captured by our farmers in the field as input. The desired output is an accurate classification of each leaf's health status—whether it is healthy, has early blight, or has late blight. This output should be presented as a straightforward message indicating the leaf’s condition to help farmers decide on the appropriate treatment._

4. Would a dashboard or an API endpoint be more beneficial for your needs?
_A dashboard would be more beneficial for our needs. Our field staff use tablets with internet connectivity, enabling them to upload images directly to the dashboard. The dashboard should then display the classification results along with any additional relevant information._

5. What is the minimum acceptable prediction accuracy for the model?
_We are aiming for at least 75% accuracy in predicting the health status of the leaves. Although our farmers will still visually confirm the results, achieving this level of accuracy would greatly speed up the process and reduce their workload._

6. How would you define success for this project?
_Success would mean drastically reducing the time and effort required to inspect and diagnose the health of our potato plants. Manual inspections are currently very time-consuming and labor-intensive. Automating this process would save valuable time and resources, allowing us to manage our crops more effectively and boost our overall yield._

7. Are there any ethical or privacy concerns associated with this project?
_We own the dataset of potato leaf images, so there are no external privacy concerns. Our legal team will handle any necessary privacy or data usage issues to ensure full compliance with relevant regulations._

8. What additional benefits do you foresee from implementing this system?
_If this project is successful, we could extend the system to other crops and diseases. Similar issues affect other plants we cultivate, and a scalable machine learning solution could be adapted to address these challenges as well. This would enhance the health and yield of all our crops, making our farming operations more efficient and sustainable._