# PRML
These are codes implementing some algorithms introduced in  "Pattern Recognition and Machine Learning" (Author: [C.M.Bishop](https://www.microsoft.com/en-us/research/people/cmbishop/?from=http%3A%2F%2Fresearch.microsoft.com%2Fen-us%2Fum%2Fpeople%2Fcmbishop%2Fprml%2F)). Python language used for these implementation.
## Required packages
- python 3
- numpy
- pandas
- matplotlib
## Installation
1. Download the file to a local folder (e.g. ~/prml_python/) by executing:  
```console
git clone https://github.com/oilneck/prml_python.git
```

2. Run Python and change your directory (~/prml_python/), then run the **`init.py`** script.  

3. Run some demonstration files in Sec1~Sec5 folder.
## Execution example
<table align="center">
<tbody>
   <tr>
       <th>sec.1</th>
       <td align="center">
       <img src="https://user-images.githubusercontent.com/60212785/76184345-f6543780-620e-11ea-9630-a82056d91f51.PNG" width="200px" alt="section1">
       </td>
       <td align="center">
       <img src="https://user-images.githubusercontent.com/60212785/76184494-7ed2d800-620f-11ea-8a14-f202440bdae6.PNG" width="280px">
      </td>
       <td align="center">
       <img src="https://user-images.githubusercontent.com/60212785/74105720-b1070080-4ba3-11ea-90b3-e56cb9769cf4.png" width="250px" alt="section1">
      </td>
   </tr>
   <tr>
      <th></th>
      <td align="center"><a href="https://github.com/oilneck/prml_python/blob/master/Sec1/Fitting_data/poly_fitting.py">polynomial fitting</a></td>
      <td align="center"><a href="https://github.com/oilneck/prml_python/blob/master/Sec1/Fitting_data/RMSE.py">mean square error</a></td>
      <td align="center"><a href="https://github.com/oilneck/prml_python/blob/master/Sec1/Fitting_data/bayesian_fitting.py">bayesian fitting</a></td>
   </tr>
   <tr>
　　<th>sec.2 </th>
       <td align="center">
<img width="160px"  alt="central_limit" src="https://user-images.githubusercontent.com/60212785/76978747-7189bc00-697a-11ea-82d6-d50a89fb9feb.PNG">
<\td>
       <td align="center">
<img width="160px"  alt="dirichlet" src="https://user-images.githubusercontent.com/60212785/76978799-81a19b80-697a-11ea-8eda-167b0ad23656.PNG"></td>
    <td align="center">
<img width="200px"  alt="gaussian_bayes" src="https://user-images.githubusercontent.com/60212785/76978847-90884e00-697a-11ea-95d9-1aedb8dfc983.PNG">
</td>
</tr>
<tr>
      <th></th>
      <td align="center"><a href="https://github.com/oilneck/prml_python/blob/master/Sec2/central_limit.py">central limit theorem</a>
</td>
<td align="center"><a href="https://github.com/oilneck/prml_python/blob/master/Sec2/dirichlet_dist.py">dirichlet distribution</a>
</td>
<td align="center"><a href="https://github.com/oilneck/prml_python/blob/master/Sec2/gamma_dist.py">Nomal gamma distribution</a>
</td>
   </tr>
  
<tr>
　　　<th>sec.3 </th>
       <td align="center">
<img width="290px" height="90px"  alt="basis" src="https://user-images.githubusercontent.com/60212785/76362305-252ff200-6364-11ea-8bd6-26acbb327d9a.PNG">
<\td>
<td align="center" > <img width="310px" alt="predictive" src="https://user-images.githubusercontent.com/60212785/76360679-cf0d7f80-6360-11ea-9bed-8ad30975bc70.PNG">
</td>
<td align="center"><img width="310px" src="https://user-images.githubusercontent.com/60212785/76708617-917f6c80-673b-11ea-88ba-cb68e0783390.PNG">
</td>
   </tr>
<tr>
<th></th>
<td align="center">
<a href="https://github.com/oilneck/prml_python/blob/master/Sec3/linear_basis.py" > linear basis function</a>
</td>
<td align="center">
<a href="https://github.com/oilneck/prml_python/blob/master/Sec3/predictive_distribution.py" > predictive distribution</a>
</td>
<td align="center">
<a href="https://github.com/oilneck/prml_python/blob/master/Sec3/kernel.py" > kernel function</a>
</td>
</tr>
     <tr>
      <th>sec.4</th>
      <td align="center">
       <img src="https://user-images.githubusercontent.com/60212785/76703211-5a956080-6713-11ea-936c-ce8e72df6a84.PNG"width="290px">
      </td>
      <td align="center">
<img src="https://user-images.githubusercontent.com/60212785/74105786-41dddc00-4ba4-11ea-9c01-ebb161f89986.png" width="220px">
      </td>
      <td align="center">
<img src="https://user-images.githubusercontent.com/60212785/76187307-58fe0100-6218-11ea-86dd-0ac3e9f5f82e.PNG"width="200px">
      </td>
   </tr>
   <tr>
      <th></th>
      <td align="center"><a href="https://github.com/oilneck/prml_python/blob/master/Sec4/sigmoid/sigmoid.py">sigmoid function</a></td>
      <td align="center"><a href="https://github.com/oilneck/prml_python/blob/master/Sec4/classification/2_class_classify.py">binary class classification</a></td>
      <td align="center"><a href="https://github.com/oilneck/prml_python/blob/master/Sec4/classification/multiclass_classify.py">multi class classification</a></td>
   </tr>
   <tr>
      <th>sec.5</th>
      <td align="center">
<img src="https://user-images.githubusercontent.com/60212785/76187603-1be63e80-6219-11ea-938b-ab31a01093ac.PNG"width="230px">
      </td>
      <td align="center"><img src="https://user-images.githubusercontent.com/60212785/74105498-b6fbe200-4ba1-11ea-9b99-879ecac3d67c.png" width="250px">
      </td>
      <td align="center">
<img src="https://user-images.githubusercontent.com/60212785/76535007-90410c00-64bd-11ea-92f8-bba26b3b5e31.PNG" width="350px">
      </td>
   </tr>
   <tr>
      <th></th>
      <td align="center"><a href="https://github.com/oilneck/prml_python/blob/master/Sec5/function_approx.py">function approximation</a></td>
      <td align="center"><a href="https://github.com/oilneck/prml_python/blob/master/Sec5/binary_classification.py">classification in NN</a></td>
      <td align="center"><a href="https://github.com/oilneck/prml_python/blob/master/Sec5/regularization.py">scaled conjugate method</a></td>
   </tr>
</tbody>
</table>

## Notebook 
> The contents of Pattern Recognition and Machine Learning
- <a href="https://nbviewer.jupyter.org/github/oilneck/prml_python/blob/master/Notebook/section1.ipynb">sec.1 : Introduction</a>
- <a href="https://nbviewer.jupyter.org/github/oilneck/prml_python/blob/master/Notebook/section2.ipynb">sec.2 : Probability distributions </a>
- <a href="https://nbviewer.jupyter.org/github/oilneck/prml_python/blob/master/Notebook/section3.ipynb">sec.3 : Linear Models for Regression </a>
- <a href="https://nbviewer.jupyter.org/github/oilneck/prml_python/blob/master/Notebook/section4.ipynb">sec.4 : Linear Models for Classification </a>
- <a href="https://nbviewer.jupyter.org/github/oilneck/prml_python/blob/master/Notebook/section5.ipynb">sec.5 : Neural Networks </a>

 > Deep learning and Convolutional neural network for image recognition
- <a href="https://nbviewer.jupyter.org/github/oilneck/prml_python/blob/master/Notebook/test_Deep_learning.ipynb"> Deep learning test </a> 【 Required libraries : numpy, sklearn (←to fetch data) 】
- <a href="https://nbviewer.jupyter.org/github/oilneck/prml_python/blob/master/Notebook/test_CNN_keras.ipynb"> Image recognition </a>【 Required libraries : keras, TensorFlow, OpenCV 】


## Archive 
<table class="table table-hover">
<tbody>
<tr>
    <td align="center" valign="top">Regularization method for neural network<br> 
    <a href="https://wixlabs-pdf-dev.appspot.com/assets/pdfjs/web/viewer.html?file=%2Fpdfproxy%3Finstance%3DPhAPrWQZ4rfZkxO607vJvgQBVJ-6erZwrBa0iW6P2iU.eyJpbnN0YW5jZUlkIjoiZWU1M2FhOTctZWJjMS00NjIwLTk5NDQtYWU3MjVmMjA0ZjM3IiwiYXBwRGVmSWQiOiIxM2VlMTBhMy1lY2I5LTdlZmYtNDI5OC1kMmY5ZjM0YWNmMGQiLCJtZXRhU2l0ZUlkIjoiM2EwMmU4ZTUtYzAzMS00ZTIxLWE3ZjItOTUyYzZmYzk2NTQ0Iiwic2lnbkRhdGUiOiIyMDIwLTAzLTI4VDE5OjAxOjQ5LjkxNVoiLCJkZW1vTW9kZSI6ZmFsc2UsImFpZCI6IjI2Yjc4MDE0LTllYTktNGNlMi04MTllLTkyODM5MzMxN2IxYyIsImJpVG9rZW4iOiJkNDUxNDI3Mi0yYmYwLTA4MDEtM2ViNi0zYjVlMzBlOTJhNzMiLCJzaXRlT3duZXJJZCI6IjVkNTdjNjUwLTA1YTktNDFiNS1iMmFiLTEyNTkxMGE5Zjk4ZCJ9%26compId%3Dcomp-k8bzb1s7%26url%3Dhttps%3A%2F%2Fdocs.wixstatic.com%2Fugd%2F5d57c6_f680a0fce2ee45b28726639a77613f7f.pdf#page=1&links=true&originalFileName=RegularizationMethod_NN&locale=ja&allowDownload=false&allowPrinting=true">Regularization_of_NN.pdf</a>
    </td>
    <td align="center" valign="top">  Convolutional neural network <br>
<a href="https://wixlabs-pdf-dev.appspot.com/assets/pdfjs/web/viewer.html?file=%2Fpdfproxy%3Finstance%3DnAtQJVl6b_8f6vNklZQi1dpTKDA1Z0NHZX_EcLmcdtY.eyJpbnN0YW5jZUlkIjoiZWU1M2FhOTctZWJjMS00NjIwLTk5NDQtYWU3MjVmMjA0ZjM3IiwiYXBwRGVmSWQiOiIxM2VlMTBhMy1lY2I5LTdlZmYtNDI5OC1kMmY5ZjM0YWNmMGQiLCJtZXRhU2l0ZUlkIjoiM2EwMmU4ZTUtYzAzMS00ZTIxLWE3ZjItOTUyYzZmYzk2NTQ0Iiwic2lnbkRhdGUiOiIyMDIwLTAzLTIxVDE5OjI5OjA2Ljc1NVoiLCJkZW1vTW9kZSI6ZmFsc2UsImFpZCI6IjI2Yjc4MDE0LTllYTktNGNlMi04MTllLTkyODM5MzMxN2IxYyIsImJpVG9rZW4iOiJkNDUxNDI3Mi0yYmYwLTA4MDEtM2ViNi0zYjVlMzBlOTJhNzMiLCJzaXRlT3duZXJJZCI6IjVkNTdjNjUwLTA1YTktNDFiNS1iMmFiLTEyNTkxMGE5Zjk4ZCJ9%26compId%3Dcomp-k8208f4w%26url%3Dhttps%3A%2F%2Fdocs.wixstatic.com%2Fugd%2F5d57c6_39e405e3617f4724a1869d4a9713e97b.pdf#page=1&links=true&originalFileName=image_recognition_nn&locale=en&allowDownload=true&allowPrinting=true">CNN.pdf</a>
</td>
</tr>
</tbody>
</table>

