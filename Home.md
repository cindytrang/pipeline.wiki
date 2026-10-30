# NLP pipeline and frontend demo

## NLP pipeline

### Project Overview ##
**Title:** Child Abuse Behavior Detection on Smartphones  

This project aims to develop and improve methods for the early detection of potential child abuse behaviours through the analysis of smartphone communications,
usually very short messages. To demonstrate the alarming system in action and the chat message evaluation process, please watch the demo video: 
https://www.youtube.com/watch?v=2zDAT3vREFY.

### Table of Contents ##
- [Background](#background)
- [Repository Structure](#repository-structure)
- [Thresholds and Labels](#thresholds-and-labels)
- [Installation and Usage](#installation-and-usage)
- [Licenses](#licenses)


### Background ##
This codebase integrates adaptations from "Early Detection of Sexual Predators in Chats" by Matthias Vogt, which is available under the MIT License (see LICENSE.txt). Data used in this project was collected by Mathias Gatti in 2020 and is also licensed under the MIT License (see "LICENSE (data).txt"). Significant enhancements were made through brainstorming and collaboration with the BF-PSR-Framework project on GitHub, which employs a rule-based approach.

### Repository Structure ##
#### Folders
- **train_flair**: Hosts all model training code, focusing on corpus handling and classifier initialization.
- **flair_util**: Provides utility scripts for model fine-tuning, utilized by the `train_flair.py` script.
- **add_predictions**: Central script where data analysis components are integrated. This script assigns data stage annotations to provide risk and warning levels.
- **laptopenv/myenv**: Those directories contain environment setups where all project dependencies are installed using pip and conda. See `environment.yml` and `requirements.txt` for details.
- **batch_scripts**: Scripts and command examples for model training and execution, tailored for use with the University of Warwick’s batch compute system. [Batch Compute Guide](https://warwick.ac.uk/fac/sci/dcs/intranet/user_guide/batch_compute)
- **resources folder**: Includes some models results and the model classifiers see some runs with final-model.pt. Using those classifiers is possible with combination to add_preditction.py file.
- **log_files**: Includes example logs and results from model performances that were trained (shows the time of training)
- **Dataset**: All data combinations created and collected throughout the project (e.g., PAN12, Sexual Variations, PJ). Includes scripts for data processing and extraction.


### Additional Files Scripts ##
- **roc_curve.py**: Generates visualizations of the receiver operating characteristic curve.
- **concrete-classes.py**: Utility script for classifier training.
- **ner.py**: Tags phrases within the text data; customizable and not used in the final rule-based model.
- **imagenet_classes**: Supports the image classifier, Alexnet.
- **requirements/environment files**: Logs the libraries used, such as numpy, flair, and pytorch versions.


### Thresholds and Labels
The demonstration visualizer is not included in the repository. However, it can be adapted from the project [Chat Visualizer](https://gitlab.com/early-sexual-predator-detection/chat-visualizer) by incorporating additional data linked to message stages. The following thresholds, based on testing with the PJ datasets, help classify predatory chats early on and can be adjusted as needed:

- **Gathering Information and Selecting the Victim**
  - Threshold: 0.55, Count Limit: 5
- **Trust Development and Establishing Credibility**
  - Threshold: 0.6, Count Limit: 3
- **Priming and Desensitizing the Target**
  - Threshold: 0.5, Count Limit: 1
- **BERT Prediction**
  - Threshold: 0.5 (high chance of predatory if the score is above)
- **Risk Window Size**
  - 6
- **Count Limit of Warnings**
  - 3
    
### Screenshots ##

<img width="1728" alt="image" src="https://github.com/user-attachments/assets/f9ac8b76-90fb-4e47-8d63-11655ec5d036">
<img width="1723" alt="image" src="https://github.com/user-attachments/assets/9b4f2a19-238a-41f8-9c42-5929cdddffb8">


### Installation and Usage ##
Please refer to the environment.txt (newenv) and requirement.txt(env) files for instructions on setting up the development environment. 
Use the batch script examples in the `batch_scripts` folder to configure the models for the University of Warwick's infrastructure or other devices.

Example command:
```bash
python add_predictions.py --eval_mode segments --window_size 124 --model_version non_quantized --run_id [SPECIFY_RUN_ID]
```
      [SPECIFY_RUN_ID] For example to run the best-performing model use: 
      --run 2024-04-04_14-04-31__bert_classifier_on_PAN12_with_seq-len-512

In the case of wanting to train the classifier with an adjusted classifier, use the example command:

```bash
python train_flair.py --dataset Corpus --project flair --seq_len 512 --model bert_classifier
```

---

## Frontend demo

### Chat Visualizer

This is a simple program that hosts a website on your computer to visualize given chat logs. It shows chat messages as a heatmap, for example to visualize the predictions of a machine learning model.

This is very handy when building early warning systems to solve [early risk detection](//early.irlab.org) problems, for example early detection of cyberbullying. With the visualization, one can better understand model predictions. This software was created as part of [a larger project on early sexual predator detection](https://early-sexual-predator-detection.gitlab.io).

![Example Visualization](https://github.com/cindytrang/pipeline/blob/main/frontend/demo.png)

The website has a nice user interface that gives an overview of the predictions for the complete chat and allows you to navigate through the chat easily.
It also supports more advanced features such as labelled messages and evaluation metrics.
The websites are generated with handlebars templates. The code is simple and you can easily customize it to your needs.


#### Setup

If you haven't already, install the latest node version (e.g. with [nvm](https://github.com/nvm-sh/nvm)). Then run `npm install` in this directory.

#### Usage

1. Run `npm start` in this directory.
2. Open `localhost:3000` in your browser.

You can also display *risk annotations* that show the current risk level after each message. If a message has a "prediction" property >= .5, it is considered *risky* and annotated with (!) in the visualization. If 5 of the last 10 messages were risky, an "alert is raised" and the respective message is annotated with (Alert). You can customize this in `options.json` as follows:

```
{
    "riskWindowSize": 10, // the number of previous messages to be considered
    "riskThreshold": 5, // the "skepticism", i.e. how many messages out of the last riskWindowSize messages need to be risky in order to raise a warning
    "showRiskAnnotations": true // whether to show (!) and (Alert) annotations
}
```

#### Adding your own data

Visualizations are organized as *Datapacks*. Each datapack is a JSON file that contains a set of chats. The messages in the chat can be annotated with metadata like
- sending time
- author name
- color indication
- labels

The format is as follows:

```javascript

{
    "datapackID": "the_ID_of_the_datapack",
    "description": "Some comments about this pack",
    "generatedAtTime": 1596026756893, // unix timestamp
    "chats": {
        "id_of_the_chat": {
            "description": "Some comments about the chat",

            // If your model is a classifier, you can add the groundtruth
            // labels of your chat and the predicted label of the model here
            "className": "positive",
            "predictedClassName": "negative",

            // appears on the right side in visualizations
            "authorOnRightSide": "Alice",

            // This array stores different content types of the chat.
            // Currently there are
            // - messages (regular text messages) and
            // - separators (displayed as horizontal rules, e.g. to indicate
            //   time has passed between messages)
            // In the future, we might add other types of content like images
            // and voice messages.
            "content": [
                {
                    "type": "message",
                    "author": "Alice",
                    "body": "Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod",
                    "time": 1596025936008,  // unix timestamp

                    // Value between 0 and 1 that controls the message color
                    // Setting this is optional. It could be set as the
                    // probability that the chat up to this message belongs to
                    // the positive class, as assigned by a machine learning
                    // model, for example.
                    "prediction": 0.3256,

                    // optional array of labels for a message
                    "labels": ["bar"],

                    // optional additional HTML class names
                    // The warning class is special and adds an (Alert) bubble
                    // next to the message.
                    "HTMLclassNames": ["warning"]
                },
                {
                    // shows as a horizontal rule
                    "type": "separator"
                }

                // more content…
            ]
        }

        // more chats…
    }
}
```

There are examples available in the `datapacks/` directory where datapacks are stored. To add your own, just create a new JSON file. Nodemon watches this folder for changes, so you don't have to restart it when you update datapacks.

You can add more datapack folders in the `nodemon.json` file. These will also be watched for changes.

#### Development

1. Run `npm run devserver` in this directory. This starts the webserver and makes node listen for debugging clients.
2. Open `localhost:3000` in your browser.
3. To debug, open the Node dev tools with the small green Node icon in the regular dev tools

#### Future Work

It would be nice to have support for images and voice messages. These can currently be displayed in a hacky way: by adding `<img/>` and `<audio/>` tags to message bodies.

The annotations for the graph of predictions over time are hacky and sometimes don't align with the graph perfectly. This should be fixed.

Further evaluation metrics like F1 could be added other than the confusion matrix.

It would also be nice if the website looked better on mobile devices.

#### Contributing

Contributions are welcome! :)


#### License

This software is licensed under the MIT Liense.
