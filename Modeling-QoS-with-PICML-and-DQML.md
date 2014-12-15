#### Overview of GME Paradigms

The `PICML` paradigm allows for modeling the structure and deployment of component based systems across multiple middlewares.  `PICML` is very generic so it does not support modeling middleware-specific features such as QoS.  The `DQML` paradigm bridges this gap by allowing modelers to define QoS properties for DDS-enabled middlewares.

#### The PICML Model

This guide is going to start with the `HelloWorld` model provided with CUTS.  The `PICML` model defines the interfaces for the `Sender` and `Receiver`, as well as Deployment Plan information.  Additionally, the model contains `CBML` information defining the behavior of the components.

With this model, there are a few interpreters we can run:

* **Deployment Plan** - This will generate the `CDD` and `CDP` files that define the physical nodes where the components will be executes as well as configuration properties
* **IDL** - This will generate the `IDL` files for the components defined in the model
* **CUTS** - This will generate the component implementations and workspace generation files to execute the model using CUTS
* **PICML to DQML** - This will transform the relevant entities in the PICML model into a DQML model

Running the `PICML to DQML` interpreter will prompt for an output directory.  **NOTE** that the output filename will be the same name as the `RootFolder`, so make sure you are not trying to overwrite your `PICML` model.

Performing the transformation will automatically create as many entities in the `DQML` model as possible.  However, `DQML` is inherently more specific than `PICML` so modelers will have to complete the `DQML` model for their deployment.

#### The DQML Model

Now that the `DQML` model has been transformed, we can now model the QoS properties for our execution.  This could include items such as deadlines, scheduling, durability, etc.

After modifying the `DQML` model as desired, running the DQML iCCM Interpreter will generate the `DPD` files necessary to execute the system with CUTS.

#### Executing with CUTS

Executing the system with QoS using CUTS is very simple.  All that is necessary is to place the `DPD` files for the various components (`Sender` and `Receiver` in the case of the HelloWorld model) into the same path as where the `dance_plan_launcher` is executed.  To support placing the files in different directories the `PICML` model must be modified to change the `ParticipantQoS` parameter to point to the appropriate location.
