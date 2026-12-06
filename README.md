### EX10 [PROJECT] Sentimental Analysis on Any Dataset Using Rapidminer
### DATE: 05/12/2026
### Name: P Sowmiya
### Reg no:212225240152
### AIM: To create a project for Sentimental Analysis on Any Dataset a Using Rapidminer
### Description: 
<div align = "justify">

### Procedure:
1) ***Import Excel data***
    <p>a. Drag the "Read Excel" operator from the IO folder onto the process canvas.
    <p>b. Double-click on the operator to open its configuration panel.
    <p>c. Specify the path to the Excel file you want to analyze.
    <p>d. Configure options such as sheet selection, header inclusion, etc.
    <p>e. Click on the "Run" button to execute the operator and import the Excel data.
2) ***Perform sentiment analysis with Generate Attributes operator***
    <p>a. Drag the "Generate Attributes" operator from the Operators panel onto the canvas.
    <p>b. Connect the output of the "Extract Sentiment" operator to the input of the "Generate Attributes" operator.
    <p>c. Double-click on the "Generate Attributes" operator to configure it.
    <p>d. Specify a name for the new sentiment attribute you want to generate (e.g., "Sentiment").
    <p>e. Choose the sentiment analysis algorithm, "VADER."
    <p>f. Click on the "Run" button to perform sentiment analysis on the Excel data and generate the sentiment attribute.
3) ***Interpret and export the results***
    <p>a. Analyze the sentiment analysis results from the generated visualizations.
    <p>b. If desired, drag the "Write Excel" operator onto the canvas to export the sentiment analysis results to a new Excel file.
    <p>c. Connect the output of the visualization operator(s) to the input of the "Write Excel" operator.
    <p>d. Configure the file path and other settings for the Excel export.
    <p>e. Click on the "Run" button to export the sentiment analysis results to a new Excel file.

### Output:
<img width="1168" height="612" alt="Screenshot 2026-12-06 152657" src="https://github.com/user-attachments/assets/1ab2a530-4c29-403b-814e-2c7ff7f04cea" />
<img width="1033" height="592" alt="Screenshot 2026-12-06 152707" src="https://github.com/user-attachments/assets/3b924cb6-906f-4baa-91f0-4d16528a66a5" />
<img width="1022" height="527" alt="Screenshot 2026-12-06 152719" src="https://github.com/user-attachments/assets/b01c22ed-968a-4e93-bbbd-8ef8873b9d6a" />
<img width="1032" height="540" alt="Screenshot 2026-12-06 152729" src="https://github.com/user-attachments/assets/b6ef4fcc-6b34-4cd8-b8c0-855cc97f2d66" />

### Result:
Successfully created a project for Sentimental Analysis on Any Dataset a Using Rapidminer
