This section contains a series of practical recipes and examples to exemplify how digital reading pipelines can be semantically modelled by following the principles outlined in [Section 3](./3_sem_modelling.md). 

Digital reading pipelines are broken down into a small number of core entities: 

-  a pipeline is made of distinct [**steps**](#pipeline-step), where the output of one step often serves as output to the following one;
- a pipeline is typically built in the context of a specific [**project**](#project), but the models and software it relies on may be reused within several pipelines across different projects;
- a pipeline uses, consumes, and produces [**digital objects**](#digital-object) (e.g., data, machine learning models, scripts, Jupyter notebooks).

For each of these entities, we define a *model*, consisting of its semantic fields (i.e., properties), and we provide examples in the form of JSON(-LD) of how these models and their fields should be mapped into semantic statements (RDF).

Finally, in the section [**URI templates**](#uri-templates) we provide some guidance for constructing URIs for specific entity types.

## Generic models

Fields marked \* are required by the SHACL shape.

### Project

**Description**: A project is the context within which a digital reading pipeline is created and implemented. (See [model documentation on Pletka](https://pletka.io/projects/PRO/models/PROM.15)).

**Fields:**

 - *Name*\*: The name of the project (LAF.6)
 - *Actor*: A person or institution participating to the project (SRDF.129)
 - *Actor role*: The role played by a given person or institution in the project (SRDF.130)
 - *Description*: A description of the project (LAF.15)
 - *URL*: The URL of an online resource providing further information about the project (SRDF.369)

 **Example**

 > The BSO image classification pipeline was created by Florian Kräutli (knowledge graph engineer) in the context of the Bilder der Schweiz Online (BSO) project (https://www.sari.uzh.ch/en/Projects/bilder-der-schweiz-online.html). The »Bilder der Schweiz online« (Images of Switzerland) initiative is a three-year project at the University of Zurich (2020-2022), jointly undertaken by Swiss Art Research Infrastructure (SARI) and the lecturer for Swiss Art and Museology at the Institute of Art History at the University of Zurich.

??? example "JSON-LD"
    ```json
    {
        "@context": [
            "https://linked.art/ns/v1/linked-art.json",
            "https://docs.swissartresearch.net/ordea-report/provolone-context.jsonld"
        ],
        "id": "ex:project/1234",
        "type": "Project",
        "identified_by": {
            "type": "Name",
            "id": "ex:project/1234/appellation/1",
            "content": "Bilder der Schweiz Online (BSO)"
        },
        "referred_to_by": {
            "type": "LinguisticObject",
            "id": "ex:project/1234/linguisticobject/1",
            "content": "The »Bilder der Schweiz online« (Images of Switzerland) initiative is a three-year project at the University of Zurich (2020-2022), jointly undertaken by Swiss Art Research Infrastructure (SARI) and the lecturer for Swiss Art and Museology at the Institute of Art History at the University of Zurich."
        },
        "crm:P01i_is_domain_of": {
            "type": "crm:PC14_carried_out_by",
            "id": "ex:project/1234/participation/1",
            "crm:P02_has_range": {
                "type": "Actor",
                "id": "ex:person/1",
                "identified_by": {
                    "type": "Name",
                    "id": "ex:person/1/appellation/1",
                    "content": "Florian Kräutli"
                }
            },
            "crm:P14.1_in_the_role_of": {
                "type": "Type",
                "id": "ex:type/role/knowledge-graph-engineer",
                "rdfs:label": "Knowledge Graph Engineer"
            }
        },
        "crm:P02i_is_range_of": {
            "type": "crm:PC67_refers_to",
            "id": "ex:project/1234/reference/1",
            "crm:P01_has_domain": {
                "type": "DigitalObject",
                "id": "https://www.sari.uzh.ch/en/Projects/bilder-der-schweiz-online.html",
                "identified_by": [
                    {
                        "type": "Name",
                        "id": "ex:digitalobject/bso-project-page/appellation/1",
                        "content": "Bilder der Schweiz Online project page"
                    },
                    {
                        "type": "Identifier",
                        "id": "ex:digitalobject/bso-project-page/appellation/2",
                        "content": "https://www.sari.uzh.ch/en/Projects/bilder-der-schweiz-online.html"
                    }
                ],
                "referred_to_by": {
                    "type": "LinguisticObject",
                    "id": "ex:digitalobject/bso-project-page/linguisticobject/1",
                    "content": "Web page of the Bilder der Schweiz Online project at SARI."
                }
            },
            "crm:P67.1_has_type": {
                "type": "Type",
                "id": "https://vocab.getty.edu/aat/300404630",
                "rdfs:label": "URL"
            }
        }
    }
    ```

### Digital object

**Description**: The digital object that is consumed/generated/used by a digital reading pipeline. (See [model documentation on Pletka](https://pletka.io/projects/PRO/models/PROM.7)).

**Fields:**

 - *Name*\*: The name of the digital object
 - *Identifier*\*: The identifier of the digital object
 - *Type*: The kind of digital object
 - *Description*\*: A description of the digital object
 - *Part of dataset*: The dataset of which a given digital object is part

  **Example**

 > The CSV file at https://raw.githubusercontent.com/swiss-art-research-net/bso-image-classification/refs/heads/main/data/imageAnnotations.csv which contains labeled data for image classification in the BSO project.

??? example "JSON-LD"
    ```json
    {
        "@context": [
            "https://linked.art/ns/v1/linked-art.json",
            "https://docs.swissartresearch.net/ordea-report/provolone-context.jsonld"
        ],
        "id": "ex:digitalobject/5678",
        "type": "DigitalObject",
        "identified_by":[
            {
                "type": "Name",
                "id": "ex:digitalobject/5678/appellation/1",
                "content": "data/imageAnnotations.csv"
            },
            {
                "type": "Identifier",
                "id": "ex:digitalobject/5678/appellation/2",
                "content": "https://raw.githubusercontent.com/swiss-art-research-net/bso-image-classification/refs/heads/main/data/imageAnnotations.csv",
                "classified_as": {
                    "type": "Type",
                    "id": "https://vocab.getty.edu/aat/300404630",
                    "rdfs:label": "URL"
                }
            }
        ],
        "referred_to_by":{
            "type": "LinguisticObject",
            "id": "ex:digitalobject/5678/linguisticobject/1",
            "content": "CSV file containing labeled data for image classification in the BSO project."
        }
    }
    ```


### Software

**Description**: A kind of digital object that is designed to be executed by a computing device and provide an algorithm for it to execute some function(s). (See [model documentation on Zellij](link)).

**Fields:**

 - *Name*\*: The name of the software
 - *Type*: The kind of software (remove?)
 - *Identifier*\*: An identifier for the software
 - *Description*\*: A description of the software
 - *URL*: The URL of an online resource providing information about the project or containing the software itself.

 **Example**

 > The Jupyter notebook available at https://github.com/swiss-art-research-net/bso-image-classification/blob/main/notebooks/model%20training.ipynb that was used to train the BSO image classification model.

??? example "JSON-LD"
    ```json
    {
        "@context": [
            "https://linked.art/ns/v1/linked-art.json",
            "https://docs.swissartresearch.net/ordea-report/provolone-context.jsonld"
        ],
        "id": "ex:software/1234",
        "type": "Software",
        "identified_by": [
            {
                "type": "Name",
                "id": "ex:software/1234/appellation/1",
                "content": "model training.ipynb"
            },
            {
                "type": "Identifier",
                "id": "ex:software/1234/appellation/2",
                "content": "https://github.com/swiss-art-research-net/bso-image-classification/blob/main/notebooks/model%20training.ipynb",
                "classified_as": {
                    "type": "Type",
                    "id": "https://vocab.getty.edu/aat/300404630",
                    "rdfs:label": "URL"
                }
            }
        ],
        "referred_to_by": {
            "type": "LinguisticObject",
            "id": "ex:software/1234/linguisticobject/1",
            "content": "The Jupyter notebook that was used to train the BSO image classification model."
        }
    }
    ```

### Service

**Description**: Any hosted service that can be used to perform tasks related to a digital reading pipeline, such as data labelling, analysis, processing, etc. (See [model documentation on Pletka](https://pletka.io/projects/PRO/models/PROM.1)).

**Fields:**

 - *Name*\*: The name of the service
 - *Type*: The type of service, typically expressed by means of a controlled vocabulary
 - *Description*\*: A description of the service
 - *Actor*: A person or institution involved in activities related to the service (e.g. development, maintenance, hosting, etc.)
 - *Actor Role*: The role played by a given person or institution with respect to the service
 - *URI*: The URI of the service

 **Example**

 > The SPARQL-based API for image similarity detection developed by Florian Kräutli for the gta project, and available at https://researchportal-staging.gta.arch.ethz.ch/sparql.

??? example "JSON-LD"
    ```json
    {
        "@context": [
            "https://linked.art/ns/v1/linked-art.json",
            "https://docs.swissartresearch.net/ordea-report/provolone-context.jsonld"
        ],
        "id": "ex:service/1234",
        "type": "crmpe:PE1_Service",
        "identified_by": {
            "type": "Name",
            "id": "ex:service/1234/appellation/1",
            "content": "GTA image similarity service"
        },
        "referred_to_by": {
            "type": "LinguisticObject",
            "id": "ex:service/1234/linguisticobject/1",
            "content": "The similarity search API for the GTA project, implemented as a SPARQL endpoint"
        },
        "crm:P01i_is_domain_of": {
            "type": "crm:PC14_carried_out_by",
            "id": "ex:service/1234/participation/1",
            "crm:P02_has_range": {
                "type": "Actor",
                "id": "ex:person/1",
                "identified_by": {
                    "type": "Name",
                    "id": "ex:person/1/appellation/1",
                    "content": "Florian Kräutli"
                }
            },
            "crm:P14.1_in_the_role_of": {
                "type": "Type",
                "id": "ex:type/role/creator",
                "rdfs:label": "Creator"
            }
        },
        "crm:P02i_is_range_of": {
            "type": "crm:PC67_refers_to",
            "id": "ex:service/1234/reference/1",
            "crm:P01_has_domain": {
                "type": "DigitalObject",
                "id": "https://researchportal-staging.gta.arch.ethz.ch/sparql?repository=default",
                "identified_by": [
                    {
                        "type": "Name",
                        "id": "ex:service/1234/endpoint/appellation/1",
                        "content": "GTA image similarity SPARQL endpoint"
                    },
                    {
                        "type": "Identifier",
                        "id": "ex:service/1234/endpoint/appellation/2",
                        "content": "https://researchportal-staging.gta.arch.ethz.ch/sparql?repository=default"
                    }
                ],
                "referred_to_by": {
                    "type": "LinguisticObject",
                    "id": "ex:service/1234/endpoint/linguisticobject/1",
                    "content": "SPARQL endpoint of the GTA image similarity service."
                }
            },
            "crm:P67.1_has_type": {
                "type": "Type",
                "id": "https://vocab.getty.edu/aat/300404630",
                "rdfs:label": "URL"
            }
        }
    }
    ```



## Pipeline-related models

### Generic pipeline step 

**Generic fields:**

 - *Type*: The type of the pipeline step, typically expressed by means of a controlled vocabulary (LAF.11)
 - *Name*\*: The name of the pipeline step (LAF.6)
 - *Description*: A brief description of the pipeline step (LAF.15)
 - *Timestamp – begin*: The timestamp of the date when a given pipeline step started (LAF.25)
 - *Timestamp – end*: The timestamp of the date when a given pipeline step ended (LAF.26)
 - *Part of project*: The project within which the pipeline step was carried out (LAF.42)
 - *Dependency*: The subsequent step in the pipeline sequence (PROF.3)

### Labelling step

**Description**: The step in a digital reading pipeline that involves creating manually labelled examples for evaluating or training a machine learning model. (See [model documentation on Zellij](link)).

**Specific fields (in addition to the generic ones):**

 - *Description*\*: A brief description of the pipeline step (LAF.15)
 - *Tool*: The digital tool to perform data labeling (SEMF.133) 
 - *Input*: The input digital objects (e.g. texts, images, etc.) on which labeling is performed (SEMF.35)
 - *Output*: A collection of manually labeled digital objects. The type of labels directly depends on the ML task at hand (SEMF.34)
 - *Log file*: Optionally, the labeling process may produce a log file where system and user actions are logged (ANTF.1)
 - *Annotator*: The human annotator(s) involved in the labeling process (LAF.21)
 - *Tool*: The digital tool to perform data labeling (SEMF.133)
 - *Platform used*: The platform where a given tool is hosted and offered as a service (PROF.20)

 **Example**

 > The image labelling step of the digital reading pipeline developed by SARI for the Bilder der Schweiz Online (BSO) project.

??? example "JSON-LD"
    ```json
    {
        "@context": [
            "https://linked.art/ns/v1/linked-art.json",
            "https://docs.swissartresearch.net/ordea-report/provolone-context.jsonld"
        ],
        "id": "ex:digitalreading/1234",
        "type": "DigitalReading",
        "identified_by": {
            "type": "Name",
            "id": "ex:digitalreading/1234/appellation/1",
            "content": "BSO Image Labeling"
        },
        "classified_as": {
            "type": "Type",
            "id": "provoc:Labelling",
            "rdfs:label": "Labelling"
        },
        "referred_to_by": {
            "type": "LinguisticObject",
            "id": "ex:digitalreading/1234/linguisticobject/1",
            "content": "The image labelling step of the digital reading pipeline developed by SARI for the Bilder der Schweiz Online (BSO) project."
        },
        "timespan": {
            "id": "ex:digitalreading/1234/timespan",
            "type": "TimeSpan",
            "begin_of_the_begin": "2023-05-12T10:15:30Z",
            "end_of_the_end": "2023-05-12T10:15:30Z"
        },
        "part_of": {
            "id": "ex:project/1234",
            "type": "Project",
            "identified_by": {
                "type": "Name",
                "id": "ex:project/1234/appellation/1",
                "content": "Bilder der Schweiz Online (BSO)"
            }
        },
        "input": {
            "id": "ex:digitalobject/1234",
            "type": "DigitalObject",
            "identified_by": [
                {
                    "type": "Name",
                    "id": "ex:digitalobject/1234/appellation/1",
                    "content": "images/"
                },
                {
                    "type": "Identifier",
                    "id": "ex:digitalobject/1234/appellation/2",
                    "content": "https://raw.githubusercontent.com/swiss-art-research-net/bso-image-classification/refs/heads/main/images/",
                    "classified_as": {
                        "type": "Type",
                        "id": "https://vocab.getty.edu/aat/300404630",
                        "rdfs:label": "URL"
                    }
                }
            ],
            "referred_to_by": {
                "type": "LinguisticObject",
                "id": "ex:digitalobject/1234/linguisticobject/1",
                "content": "Folder containing downloaded images."
            }
        },
        "output": {
            "id": "ex:digitalobject/5678",
            "type": "DigitalObject",
            "identified_by": [
                {
                    "type": "Name",
                    "id": "ex:digitalobject/5678/appellation/1",
                    "content": "data/imageAnnotations.csv"
                },
                {
                    "type": "Identifier",
                    "id": "ex:digitalobject/5678/appellation/2",
                    "content": "https://raw.githubusercontent.com/swiss-art-research-net/bso-image-classification/refs/heads/main/data/imageAnnotations.csv",
                    "classified_as": {
                        "type": "Type",
                        "id": "https://vocab.getty.edu/aat/300404630",
                        "rdfs:label": "URL"
                    }
                }
            ],
            "referred_to_by": {
                "type": "LinguisticObject",
                "id": "ex:digitalobject/5678/linguisticobject/1",
                "content": "CSV file containing labeled data for image classification in the BSO project."
            }
        },
        "has_dependency": {
            "id": "ex:digitalreading/5678",
            "type": "Activity",
            "_label": "BSO Model Training",
            "classified_as": {
                "type": "Type",
                "id": "provoc:Training",
                "rdfs:label": "Training"
            }
        }
    }
    ```

### Model training step

**Description**: The step of a digital reading pipeline that consists in training a machine learning statistical model for performing a given task, typically by means of a manually labelled dataset (See [model documentation on Pletka](https://pletka.io/projects/PRO/models/PROM.3)).

**Fields:**

 - *Name*\*: The name of the pipeline step (LAF.6)
 - *Description*\*: A brief description of the pipeline step (LAF.15)
 - *Input*: The labeled data (e.g. texts, images, etc.) that was used to train the model (SEMF.35)
 - *Output*: The trained model produced (SEMF.34)
 - *Log file*: Optionally, the model training process may produce a log file (PROF.1)
 - *Code*: Script/notebook used to train the model. (SEMF.133)
 - *Service*: External platform used to train the model (e.g. Roboflow Train) (PROF.20)

 **Example**

 > The model training step of the digital reading pipeline developed by SARI for the Bilder der Schweiz Online (BSO) project. A dataset of manually labelled images, contained in the `...` folder, is used to train the model, and the trained model is then saved at `...`. 

??? example "JSON-LD"
    ```json
    {
        "@context": [
            "https://linked.art/ns/v1/linked-art.json",
            "https://docs.swissartresearch.net/ordea-report/provolone-context.jsonld"
        ],
        "id": "ex:digitalreading/5678",
        "type": "DigitalReading",
        "identified_by": {
            "type": "Name",
            "id": "ex:digitalreading/5678/appellation/1",
            "content": "BSO Image Classification Model Training Step"
        },
        "classified_as": {
            "type": "Type",
            "id": "provoc:Training",
            "rdfs:label": "Training"
        },
        "referred_to_by": {
            "type": "LinguisticObject",
            "id": "ex:digitalreading/5678/linguisticobject/1",
            "content": "The model training step of the digital reading pipeline developed by SARI for the Bilder der Schweiz Online (BSO) project. A dataset of manually labelled images (data/imageAnnotations.csv) is used to train the model, and the trained model is then saved as models/model.pkl."
        },
        "timespan": {
            "id": "ex:digitalreading/5678/timespan",
            "type": "TimeSpan",
            "begin_of_the_begin": "2023-05-12T10:15:30Z",
            "end_of_the_end": "2023-05-12T10:19:30Z"
        },
        "part_of": {
            "id": "ex:project/1234",
            "type": "Project",
            "identified_by": {
                "type": "Name",
                "id": "ex:project/1234/appellation/1",
                "content": "Bilder der Schweiz Online (BSO)"
            }
        },
        "code": {
            "id": "ex:software/101112",
            "type": "Software",
            "identified_by": [
                {
                    "type": "Name",
                    "id": "ex:software/101112/appellation/1",
                    "content": "model training.ipynb"
                },
                {
                    "type": "Identifier",
                    "id": "ex:software/101112/appellation/2",
                    "content": "https://github.com/swiss-art-research-net/bso-image-classification/blob/main/notebooks/model%20training.ipynb",
                    "classified_as": {
                        "type": "Type",
                        "id": "https://vocab.getty.edu/aat/300404630",
                        "rdfs:label": "URL"
                    }
                }
            ],
            "referred_to_by": {
                "type": "LinguisticObject",
                "id": "ex:software/101112/linguisticobject/1",
                "content": "The Jupyter notebook used to train the model for the BSO image classification pipeline."
            }
        },
        "input": {
            "id": "ex:digitalobject/5678",
            "type": "DigitalObject",
            "identified_by": [
                {
                    "type": "Name",
                    "id": "ex:digitalobject/5678/appellation/1",
                    "content": "data/imageAnnotations.csv"
                },
                {
                    "type": "Identifier",
                    "id": "ex:digitalobject/5678/appellation/2",
                    "content": "https://raw.githubusercontent.com/swiss-art-research-net/bso-image-classification/refs/heads/main/data/imageAnnotations.csv",
                    "classified_as": {
                        "type": "Type",
                        "id": "https://vocab.getty.edu/aat/300404630",
                        "rdfs:label": "URL"
                    }
                }
            ],
            "referred_to_by": {
                "type": "LinguisticObject",
                "id": "ex:digitalobject/5678/linguisticobject/1",
                "content": "CSV file containing labeled data for image classification in the BSO project."
            }
        },
        "output": {
            "id": "ex:digitalobject/91011",
            "type": "DigitalObject",
            "identified_by": [
                {
                    "type": "Name",
                    "id": "ex:digitalobject/91011/appellation/1",
                    "content": "model.pkl"
                },
                {
                    "type": "Identifier",
                    "id": "ex:digitalobject/91011/appellation/2",
                    "content": "https://github.com/swiss-art-research-net/bso-image-classification/blob/main/models/model.pkl",
                    "classified_as": {
                        "type": "Type",
                        "id": "https://vocab.getty.edu/aat/300404630",
                        "rdfs:label": "URL"
                    }
                }
            ],
            "referred_to_by": {
                "type": "LinguisticObject",
                "id": "ex:digitalobject/91011/linguisticobject/1",
                "content": "Image classification model trained on manually labelled BSO data."
            }
        },
        "has_dependency": {
            "id": "ex:digitalreading/101112",
            "type": "Activity",
            "_label": "BSO Image Classification Prediction",
            "classified_as": {
                "type": "Type",
                "id": "provoc:Prediction",
                "rdfs:label": "Prediction"
            }
        }
    }
    ```

### Prediction step

**Description**: The step of a digital reading pipeline at which a statistical machine learning model makes predictions on unseen data (See [model documentation on Pletka](https://pletka.io/projects/PRO/models/PROM.4)).

**Fields:**

- *Name*\*: The name of the pipeline step (LAF.6)
- *Description*\*: A brief description of the pipeline step (LAF.15)
- *Input*: A set of input digital objects (SEMF.35)
- *Output*: Digital object(s) containing the model's predictions (SEMF.34)
- *Log file*: Optionally, the prediction process may produce a log file (ANTF.1)
- *Code*: Script/notebook used to obtain the predictions (SEMF.133)
- *Model*: The trained model used to generate predictions (SEMF.35)
- *API*: External API service used to obtain the predictions, as an alternative to a (local) model (PROF.20).

 **Example**

 > The prediction step of the BSO image classification pipeline; it takes as input the images at `images/`, it classifies them by using the trained model `model.pkl` for inference, and finally writes the predictions to file `output/predictions.csv`.

??? example "JSON-LD"
    ```json
    {
        "@context": [
            "https://linked.art/ns/v1/linked-art.json",
            "https://docs.swissartresearch.net/ordea-report/provolone-context.jsonld"
        ],
        "id": "ex:digitalreading/101112",
        "type": "DigitalReading",
        "identified_by": {
            "type": "Name",
            "id": "ex:digitalreading/101112/appellation/1",
            "content": "BSO Image Classification Prediction"
        },
        "classified_as": {
            "type": "Type",
            "id": "provoc:Prediction",
            "rdfs:label": "Prediction"
        },
        "referred_to_by": {
            "type": "LinguisticObject",
            "id": "ex:digitalreading/101112/linguisticobject/1",
            "content": "Prediction of image classes on unseen data from the BSO project."
        },
        "timespan": {
            "id": "ex:digitalreading/101112/timespan",
            "type": "TimeSpan",
            "begin_of_the_begin": "2023-05-12T10:15:30Z",
            "end_of_the_end": "2023-05-12T10:19:30Z"
        },
        "part_of": {
            "id": "ex:project/1234",
            "type": "Project",
            "identified_by": {
                "type": "Name",
                "id": "ex:project/1234/appellation/1",
                "content": "Bilder der Schweiz Online (BSO)"
            }
        },
        "code": {
            "id": "ex:software/91011",
            "type": "Software",
            "identified_by": [
                {
                    "type": "Name",
                    "id": "ex:software/91011/appellation/1",
                    "content": "classify images.ipynb"
                },
                {
                    "type": "Identifier",
                    "id": "ex:software/91011/appellation/2",
                    "content": "https://github.com/swiss-art-research-net/bso-image-classification/blob/main/notebooks/classify%20images.ipynb",
                    "classified_as": {
                        "type": "Type",
                        "id": "https://vocab.getty.edu/aat/300404630",
                        "rdfs:label": "URL"
                    }
                }
            ],
            "referred_to_by": {
                "type": "LinguisticObject",
                "id": "ex:software/91011/linguisticobject/1",
                "content": "The Jupyter notebook that was used to run inference on unseen BSO images by using the trained model."
            }
        },
        "model": {
            "id": "ex:digitalobject/91011",
            "type": "DigitalObject",
            "identified_by": [
                {
                    "type": "Name",
                    "id": "ex:digitalobject/91011/appellation/1",
                    "content": "model.pkl"
                },
                {
                    "type": "Identifier",
                    "id": "ex:digitalobject/91011/appellation/2",
                    "content": "https://github.com/swiss-art-research-net/bso-image-classification/blob/main/models/model.pkl",
                    "classified_as": {
                        "type": "Type",
                        "id": "https://vocab.getty.edu/aat/300404630",
                        "rdfs:label": "URL"
                    }
                }
            ],
            "referred_to_by": {
                "type": "LinguisticObject",
                "id": "ex:digitalobject/91011/linguisticobject/1",
                "content": "Image classification model trained on manually labelled BSO data."
            }
        },
        "input": {
            "id": "ex:digitalobject/1234",
            "type": "DigitalObject",
            "identified_by": [
                {
                    "type": "Name",
                    "id": "ex:digitalobject/1234/appellation/1",
                    "content": "images/"
                },
                {
                    "type": "Identifier",
                    "id": "ex:digitalobject/1234/appellation/2",
                    "content": "https://raw.githubusercontent.com/swiss-art-research-net/bso-image-classification/refs/heads/main/images/",
                    "classified_as": {
                        "type": "Type",
                        "id": "https://vocab.getty.edu/aat/300404630",
                        "rdfs:label": "URL"
                    }
                }
            ],
            "referred_to_by": {
                "type": "LinguisticObject",
                "id": "ex:digitalobject/1234/linguisticobject/1",
                "content": "Folder containing downloaded images."
            }
        },
        "output": {
            "id": "ex:digitalobject/151617",
            "type": "DigitalObject",
            "identified_by": [
                {
                    "type": "Name",
                    "id": "ex:digitalobject/151617/appellation/1",
                    "content": "output/predictions.csv"
                },
                {
                    "type": "Identifier",
                    "id": "ex:digitalobject/151617/appellation/2",
                    "content": "https://github.com/swiss-art-research-net/bso-image-classification/blob/main/output/predictions.csv",
                    "classified_as": {
                        "type": "Type",
                        "id": "https://vocab.getty.edu/aat/300404630",
                        "rdfs:label": "URL"
                    }
                }
            ],
            "referred_to_by": {
                "type": "LinguisticObject",
                "id": "ex:digitalobject/151617/linguisticobject/1",
                "content": "The file where the image classification results are written."
            }
        }
    }
    ```

### Data transformation step

**Description**: The step of a digital reading pipeline that consists in transforming data into a derivative form (e.g., format conversion, binarisation of images, etc.), often performed as a pre-processing step (See [model documentation on Pletka](https://pletka.io/projects/PRO/models/PROM.5)).

**Specific fields (in addition to the generic ones):**

- *Input*: A set of digital objects to transform (SEMF.35)
- *Output*: A derivative version of the input digital objects (SEMF.34)
- *Log file*: Optionally, the prediction process may produce a log file (ANTF.1)
- *Code*: Script/notebook used to perform the data transformation (SEMF.133)
- *API*: External API service used to perform the data transformation (PROF.20).

 **Example**

 > In the BSO image classification pipeline, the CSV file contaning the model's predictions (`output/predictions.csv`) is transformed into RDF format (`output/classifications.trig`) by means of the Jupyter notebook `notebooks/create RDF output.ipynb`. 

??? example "JSON-LD"
    ```json
    {
        "@context": [
            "https://linked.art/ns/v1/linked-art.json",
            "https://docs.swissartresearch.net/ordea-report/provolone-context.jsonld"
        ],
        "id": "ex:digitalreading/131415",
        "type": "DigitalMachineEvent",
        "identified_by": {
            "type": "Name",
            "id": "ex:digitalreading/131415/appellation/1",
            "content": "BSO Image Classification pipeline – CSV to RDF conversion"
        },
        "classified_as": {
            "type": "Type",
            "id": "provoc:Transformation",
            "rdfs:label": "Transformation"
        },
        "referred_to_by": {
            "type": "LinguisticObject",
            "id": "ex:digitalreading/131415/linguisticobject/1",
            "content": "Conversion of model's predictions from CSV to RDF format"
        },
        "timespan": {
            "id": "ex:digitalreading/131415/timespan",
            "type": "TimeSpan",
            "begin_of_the_begin": "2023-05-12T10:15:30Z",
            "end_of_the_end": "2023-05-12T10:19:30Z"
        },
        "part_of": {
            "id": "ex:project/1234",
            "type": "Project",
            "identified_by": {
                "type": "Name",
                "id": "ex:project/1234/appellation/1",
                "content": "Bilder der Schweiz Online (BSO)"
            }
        },
        "code": {
            "id": "ex:software/5678",
            "type": "Software",
            "identified_by": [
                {
                    "type": "Name",
                    "id": "ex:software/5678/appellation/1",
                    "content": "create RDF output.ipynb"
                },
                {
                    "type": "Identifier",
                    "id": "ex:software/5678/appellation/2",
                    "content": "https://github.com/swiss-art-research-net/bso-image-classification/blob/main/notebooks/create%20RDF%20output.ipynb",
                    "classified_as": {
                        "type": "Type",
                        "id": "https://vocab.getty.edu/aat/300404630",
                        "rdfs:label": "URL"
                    }
                }
            ],
            "referred_to_by": {
                "type": "LinguisticObject",
                "id": "ex:software/5678/linguisticobject/1",
                "content": "The Jupyter notebook that was used to convert the model's predictions from CSV to RDF format."
            }
        },
        "input": {
            "id": "ex:digitalobject/151617",
            "type": "DigitalObject",
            "identified_by": [
                {
                    "type": "Name",
                    "id": "ex:digitalobject/151617/appellation/1",
                    "content": "output/predictions.csv"
                },
                {
                    "type": "Identifier",
                    "id": "ex:digitalobject/151617/appellation/2",
                    "content": "https://github.com/swiss-art-research-net/bso-image-classification/blob/main/output/predictions.csv",
                    "classified_as": {
                        "type": "Type",
                        "id": "https://vocab.getty.edu/aat/300404630",
                        "rdfs:label": "URL"
                    }
                }
            ],
            "referred_to_by": {
                "type": "LinguisticObject",
                "id": "ex:digitalobject/151617/linguisticobject/1",
                "content": "The CSV file where the image classification results are written."
            }
        },
        "output": {
            "id": "ex:digitalobject/181920",
            "type": "DigitalObject",
            "identified_by": [
                {
                    "type": "Name",
                    "id": "ex:digitalobject/181920/appellation/1",
                    "content": "output/classifications.trig"
                },
                {
                    "type": "Identifier",
                    "id": "ex:digitalobject/181920/appellation/2",
                    "content": "https://github.com/swiss-art-research-net/bso-image-classification/blob/main/output/classifications.trig",
                    "classified_as": {
                        "type": "Type",
                        "id": "https://vocab.getty.edu/aat/300404630",
                        "rdfs:label": "URL"
                    }
                }
            ],
            "referred_to_by": {
                "type": "LinguisticObject",
                "id": "ex:digitalobject/181920/linguisticobject/1",
                "content": "The converted file where the image classification results in RDF format are written."
            }
        }
    }
    ```

### Data analysis step

🚧 This section is still work-in-progress 🔜

**Fields:**

 - *Name*\*: The name of the pipeline step (LAF.6)

**Example**

??? example "JSON-LD"
    ```json
    {
        "@context": [
            "https://linked.art/ns/v1/linked-art.json",
            "https://docs.swissartresearch.net/ordea-report/provolone-context.jsonld"
        ],
        "id": "ex:digitalanalysis/1234",
        "type": "aaao:ZE62_Digital_Analysis",
        "identified_by": {
            "type": "Name",
            "id": "ex:digitalanalysis/1234/appellation/1",
            "content": "BSO image classification results analysis"
        },
        "referred_to_by": {
            "type": "LinguisticObject",
            "id": "ex:digitalanalysis/1234/linguisticobject/1",
            "content": "Analysis of the image classification results produced in the BSO project."
        }
    }
    ```

## Semantics-related models

### Image classification

**Description**: The automatic classification of a digital object according to a pre-defined taxonomy, produced by a digital reading pipeline (See [model documentation on Pletka](https://pletka.io/projects/PRO/models/PROM.10)).

**Fields:**

- *Timestamp*: The date or date range when the classification was performed (LAF.25)
- *Target*: The digital object being classified (PROF.4)
- *Class label*\*: The classification label assigned by the model's prediction (ANTF.5)
- *Class label URI*\*: The URI where a definition of the label used can be found (ANTF.6)
- *Ascribed relation*\*: The classification relation ascribed to the object; for this model it is crm:P2_has_type (PROF.21)
- *Confidence score*: Model's confidence in predicting a given label for the target digital object (ANTF.2)
- *Is produced by*: Links to the pipeline step (prediction) that produced the classification (PROF.7)

**Example**

> In the context of the BSO project, the classification of image `zbz-010462860` as being of type `landscape`, as predicted by the BSO image classification pipeline/model, with a confidence score of `0.099732`.

??? example "JSON-LD"
    ```json
    {
        "@context": [
            "https://linked.art/ns/v1/linked-art.json",
            "https://docs.swissartresearch.net/ordea-report/provolone-context.jsonld"
        ],
        "id": "ex:classificatorystatus/1234",
        "type": "aaao:ZE4_Classificatory_Status",
        "_label": "Classification of image zbz-010462860 as landscape",
        "referred_to_by": {
            "type": "LinguisticObject",
            "id": "ex:classificatorystatus/1234/linguisticobject/1",
            "content": "Image zbz-010462860 classified as landscape by the BSO image classification model."
        },
        "has_target": {
            "id": "https://resource.swissartresearch.net/artwork/zbz-010462860",
            "type": "DigitalObject",
            "identified_by": [
                {
                    "type": "Name",
                    "id": "ex:digitalobject/zbz-010462860/appellation/1",
                    "content": "Image zbz-010462860"
                },
                {
                    "type": "Identifier",
                    "id": "ex:digitalobject/zbz-010462860/appellation/2",
                    "content": "zbz-010462860"
                }
            ],
            "referred_to_by": {
                "type": "LinguisticObject",
                "id": "ex:digitalobject/zbz-010462860/linguisticobject/1",
                "content": "Image zbz-010462860, the digital object classified in the BSO image classification example."
            }
        },
        "classified_as": {
            "id": "https://example.swissartresearch.net/type/classification/landscape",
            "type": "Type",
            "_label": "landscape"
        },
        "aaao:ZP13_ascribes_classification_relation": {
            "id": "crm:P2_has_type",
            "type": "Type"
        },
        "is_produced_by": {
            "id": "ex:digitalreading/101112",
            "type": "DigitalReading",
            "identified_by": {
                "type": "Name",
                "id": "ex:digitalreading/101112/appellation/1",
                "content": "BSO Image Classification Prediction"
            },
            "classified_as": {
                "type": "Type",
                "id": "provoc:Prediction",
                "rdfs:label": "Prediction"
            },
            "referred_to_by": {
                "type": "LinguisticObject",
                "id": "ex:digitalreading/101112/linguisticobject/1",
                "content": "Prediction of image classes on unseen data from the BSO project."
            }
        },
        "confidence": {
            "id": "ex:classificatorystatus/1234/confidence",
            "type": "Dimension",
            "value": 0.099732,
            "unit": {
                "id": "http://qudt.org/vocab/unit/UNITLESS",
                "type": "MeasurementUnit",
                "_label": "unitless"
            }
        },
        "timespan": {
            "id": "ex:classificatorystatus/1234/timespan",
            "type": "TimeSpan",
            "begin_of_the_begin": "2023-05-12T10:15:30Z"
        }
    }
    ```

### Image similarity detection

**Description**: The similarity between any two digital objects (source, target) as detected by a digital reading pipeline (See [model documentation on Pletka](https://pletka.io/projects/PRO/models/PROM.11)).

**Fields:**

- *Timestamp*: The date or date range when the similarity was detected (LAF.25)
- *Source*: The first digital object to be compared (PROF.8)
- *Target*\*: The second digital object to be compared (PROF.9)
- *Similarity relation*\*: The similarity relation ascribed between the objects; for this model it is crm:P130_shows_features_of (PROF.10)
- *Similarity Status Mode*: The mode of being similar (PROF.11)
- *Similarity score*: A score representing the degree of similarity between two digital objects (PROF.2)
- *Is produced by*: Links to the pipeline step that detected the similarity (PROF.7)

**Example**

> The similarity between image https://iiif.gta.arch.ethz.ch/iiif/2/cms-182741 and image https://iiif.gta.arch.ethz.ch/iiif/2/cms-132259 is of 87.7, as computed by the GTA image similarity API on 7/10/2025.

??? example "JSON-LD"
    ```json
    {
        "@context": [
            "https://linked.art/ns/v1/linked-art.json",
            "https://docs.swissartresearch.net/ordea-report/provolone-context.jsonld"
        ],
        "id": "ex:similaritystatus/1234",
        "type": "aaao:ZE14_Similarity_Status",
        "_label": "Similarity between images cms-182741 and cms-132259",
        "referred_to_by": {
            "type": "LinguisticObject",
            "id": "ex:similaritystatus/1234/linguisticobject/1",
            "content": "Images cms-182741 and cms-132259 have a similarity score of 87.7, as computed by the GTA image similarity API."
        },
        "aaao:ZP43_has_similarity_subject": {
            "id": "https://iiif.gta.arch.ethz.ch/iiif/2/cms-182741",
            "type": "DigitalObject",
            "identified_by": [
                {
                    "type": "Name",
                    "id": "ex:digitalobject/cms-182741/appellation/1",
                    "content": "Image cms-182741"
                },
                {
                    "type": "Identifier",
                    "id": "ex:digitalobject/cms-182741/appellation/2",
                    "content": "cms-182741"
                }
            ],
            "referred_to_by": {
                "type": "LinguisticObject",
                "id": "ex:digitalobject/cms-182741/linguisticobject/1",
                "content": "Image cms-182741, one of the two images compared by the GTA image similarity API."
            }
        },
        "aaao:ZP44_ascribes_similarity_target": {
            "id": "https://iiif.gta.arch.ethz.ch/iiif/2/cms-132259",
            "type": "DigitalObject",
            "identified_by": [
                {
                    "type": "Name",
                    "id": "ex:digitalobject/cms-132259/appellation/1",
                    "content": "Image cms-132259"
                },
                {
                    "type": "Identifier",
                    "id": "ex:digitalobject/cms-132259/appellation/2",
                    "content": "cms-132259"
                }
            ],
            "referred_to_by": {
                "type": "LinguisticObject",
                "id": "ex:digitalobject/cms-132259/linguisticobject/1",
                "content": "Image cms-132259, one of the two images compared by the GTA image similarity API."
            }
        },
        "aaao:ZP45_ascribes_similarity_relation": {
            "id": "crm:P130_shows_features_of",
            "type": "Type"
        },
        "aaao:ZP122_has_ascribed_dimension": {
            "id": "ex:similaritystatus/1234/dimension",
            "type": "Dimension",
            "classified_as": {
                "id": "https://vocabulary.swissartresearch.net/provolone/SimilarityScore",
                "type": "Type",
                "_label": "Similarity score"
            },
            "value": 87.7,
            "unit": {
                "id": "http://qudt.org/vocab/unit/UNITLESS",
                "type": "MeasurementUnit",
                "_label": "unitless"
            }
        },
        "is_produced_by": {
            "id": "ex:digitalreading/161718",
            "type": "DigitalReading",
            "identified_by": {
                "type": "Name",
                "id": "ex:digitalreading/161718/appellation/1",
                "content": "GTA image similarity detection"
            },
            "referred_to_by": {
                "type": "LinguisticObject",
                "id": "ex:digitalreading/161718/linguisticobject/1",
                "content": "Similarity between images cms-182741 and cms-132259, computed by the GTA image similarity API."
            },
            "crmpe:PP61_used_service": {
                "id": "ex:service/1234",
                "type": "crmpe:PE1_Service",
                "identified_by": {
                    "type": "Name",
                    "id": "ex:service/1234/appellation/1",
                    "content": "GTA image similarity service"
                },
                "referred_to_by": {
                    "type": "LinguisticObject",
                    "id": "ex:service/1234/linguisticobject/1",
                    "content": "The similarity search API for the GTA project, implemented as a SPARQL endpoint"
                }
            }
        },
        "timespan": {
            "id": "ex:similaritystatus/1234/timespan",
            "type": "TimeSpan",
            "begin_of_the_begin": "2025-10-07T00:00:00+02:00",
            "end_of_the_end": "2025-10-07T23:59:59+02:00"
        }
    }
    ```

### Image segmentation

**Description**: The segmentation of an image into multiple segments, as produced by a digital reading pipeline (See [model documentation on Pletka](https://pletka.io/projects/PRO/models/PROM.19)).

**Fields:**

- *Timestamp*: The date or date range when the image segmentation was carried out (LAF.25)
- *Target*: The digital object being segmented (PROF.27)
- *Referenced classification*\*: The kind of object represented by segment (PROF.31)
- *Reference relation*\*: The referential relation asserted to hold between the detected segment and the referenced object (PROF.29)
- *Reference relation mode*: The mode of reference between the enriched digital object and the referenced object (PROF.30)
- *Confidence score*: Model's confidence in segmenting the target digital object (PROF.2)
- *Is produced by*: Links to the pipeline step (prediction) that produced the segmentation (PROF.7)

**Example**
> The segmentation process applied to image https://iiif.gta.arch.ethz.ch/iiif/2/cms-147471 (the original image) produced a segmented image, https://iiif.gta.arch.ethz.ch/iiif/2/cms-147471/8083,2548,1072,1810/800,/0/default.jpg, corresponding to the region of the original that starts at pixel (8083, 2548) and measures 1072 x 1810 pixels. The segmented image is incorporated in the original image and is a derivative of it, and it represents a feature of a given type (`feature type`).
>
> The original image can be inspected at:
> https://jbhoward-dublin.github.io/IIIF-imageManipulation/index.html?imageID=https://iiif.gta.arch.ethz.ch/iiif/2/cms-147471

??? example "JSON-LD"
    ```json
    {
        "@context": [
            "https://linked.art/ns/v1/linked-art.json",
            "https://docs.swissartresearch.net/ordea-report/provolone-context.jsonld"
        ],
        "@graph": [
            {
                "id": "ex:digitalreading/192021",
                "type": "DigitalReading",
                "identified_by": {
                    "type": "Name",
                    "id": "ex:digitalreading/192021/appellation/1",
                    "content": "Segmentation process"
                },
                "referred_to_by": {
                    "type": "LinguisticObject",
                    "id": "ex:digitalreading/192021/linguisticobject/1",
                    "content": "Segmentation of image cms-147471 into a region starting at pixel (8083, 2548) and measuring 1072 x 1810 pixels."
                },
                "classified_as": {
                    "id": "https://vocabulary.swissartresearch.net/provolone/ImageSegmentation",
                    "type": "Type",
                    "_label": "Image segmentation"
                },
                "input": {
                    "id": "https://iiif.gta.arch.ethz.ch/iiif/2/cms-147471",
                    "type": "DigitalObject",
                    "identified_by": [
                        {
                            "type": "Name",
                            "id": "ex:digitalobject/cms-147471/appellation/1",
                            "content": "Image cms-147471"
                        },
                        {
                            "type": "Identifier",
                            "id": "ex:digitalobject/cms-147471/appellation/2",
                            "content": "cms-147471"
                        }
                    ],
                    "referred_to_by": {
                        "type": "LinguisticObject",
                        "id": "ex:digitalobject/cms-147471/linguisticobject/1",
                        "content": "Image cms-147471, the original image segmented in the GTA example."
                    }
                },
                "output": {
                    "id": "https://iiif.gta.arch.ethz.ch/iiif/2/cms-147471/8083,2548,1072,1810/800,/0/default.jpg",
                    "type": "DigitalObject",
                    "identified_by": [
                        {
                            "type": "Name",
                            "id": "ex:digitalobject/cms-147471-segment/appellation/1",
                            "content": "Segment of image cms-147471"
                        },
                        {
                            "type": "Identifier",
                            "id": "ex:digitalobject/cms-147471-segment/appellation/2",
                            "content": "cms-147471/8083,2548,1072,1810"
                        }
                    ],
                    "referred_to_by": {
                        "type": "LinguisticObject",
                        "id": "ex:digitalobject/cms-147471-segment/linguisticobject/1",
                        "content": "Region of image cms-147471 starting at pixel (8083, 2548) and measuring 1072 x 1810 pixels."
                    },
                    "crm:P165i_is_incorporated_in": {
                        "id": "https://iiif.gta.arch.ethz.ch/iiif/2/cms-147471"
                    }
                }
            },
            {
                "id": "ex:similaritystatus/5678",
                "type": "aaao:ZE14_Similarity_Status",
                "_label": "Similarity relation between segment and original",
                "is_produced_by": {
                    "id": "ex:digitalreading/192021"
                },
                "aaao:ZP43_has_similarity_subject": {
                    "id": "https://iiif.gta.arch.ethz.ch/iiif/2/cms-147471/8083,2548,1072,1810/800,/0/default.jpg"
                },
                "aaao:ZP44_ascribes_similarity_target": {
                    "id": "https://iiif.gta.arch.ethz.ch/iiif/2/cms-147471"
                },
                "aaao:ZP45_ascribes_similarity_relation": {
                    "id": "ex:type/derivative",
                    "type": "Type",
                    "_label": "derivative"
                }
            },
            {
                "id": "ex:referentialstatus/1234",
                "type": "aaao:ZE12_Referential_Status",
                "_label": "Feature element of segment",
                "is_produced_by": {
                    "id": "ex:digitalreading/192021"
                },
                "aaao:ZP35_has_referential_subject": {
                    "id": "https://iiif.gta.arch.ethz.ch/iiif/2/cms-147471/8083,2548,1072,1810/800,/0/default.jpg"
                },
                "aaao:ZP36_ascribes_referent": {
                    "id": "ex:type/feature-type",
                    "type": "Type",
                    "_label": "feature type"
                },
                "aaao:ZP37_ascribes_referential_relation": {
                    "id": "crm:P67_refers_to",
                    "type": "Type"
                },
                "aaao:ZP38_ascribes_referential_mode": {
                    "id": "crm:P138_represents",
                    "type": "Type"
                }
            }
        ]
    }
    ```

<!--

### Image geo-referencing (generic)

**Description**: TODO (See [model documentation on Zellij]()).

**Fields:**

- *Timestamp*:  
- *Target*:
- *Ascribed Place*:
- *Ascribed Relation*:
- *Is produced by*: Links to the pipeline step that detected the similarity (XYZ)
- *Confidence score*: 

**Example**

> TODO.

### Image geo-referencing (place of creation)

**Description**: TODO (See [model documentation on Zellij]()).

**Fields:**

- *Timestamp*: The date or date range when the image digital object was geo-referenced. 
- *Target*:
- *Ascribed Place*:
- *Ascribed Relation*:
- *Is produced by*: Links to the pipeline step that detected the similarity (XYZ)
- *Confidence score*: 

**Example**

> TODO.

### Colour scheme extraction

-->