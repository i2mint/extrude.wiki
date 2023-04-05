Extrude is meant to enable the creation of frameworks to minimize the boilerplate needed to assemble components into apps that can be deployed. It is not meant to be used to create production apps, but proof of concept apps that can be used as a function point of departure 
in creating production apps. How much of the proof of concept can be reused in prod depends on the context. 
Extrude wants to:
- Enable easier collaboration (see arguments made by tools like swagger for example) by providing a way to express use cases in code and inject the services it needs, and deploy apps, as a separate concern
- Allow us to be more agile in getting tools in the hands of at least our internal non-developers
- Give us a common concrete goal (building up a towards a full framework for our business) to shed light on the reusable components we have, need, or need to review. It's those reusable components that are what we actually use in prod.


_Note: To simplify the description here, we'll use concrete objects and particular names, 
but the general function of these should be considered to understand the fuller scope of the effort. 
For example, we'll talk of `dag`, but it's general function is 
"a collection of linked functions with rules on how to carry out computations using them". 
Or we will talk of `app`, but it's general function is 
"an object that holds all or most of the information we need to deploy/make an actual 
user-oriented application"._


We'd like to be able to start with a use case, expressed in some subset of python, such as:

```python
def src_to_model_outputs():
    wfs = get_wfs(src_to_wf, data_src)
    chks = chunk_waveforms(chunker, wfs)
    fvs = compute_fvs(featurizer, chks)
    model_outputs = compute_model_outputs(model, fvs)
```

and from that be able to get a `DAG`:

```python
dag = code_to_dag(src_to_model_outputs, ...)
```

that gives us a working scaffolding that enables coordination of different team members. 

We want to be able to create different python objects from this `dag` such as 
visualization objects (such as `dag.dot_digraph()` -- see [image generated here](#dag-image)) 
or injecting dependencies so the dag can operate and be tested, or making `app` objects that we can deploy.


- dag's where we injected the need dependencies functions (here `get_wfs`, `chunk_waveforms`, `compute_fvs`, and `compute_model_outputs `) to carry out or test use case in various environments (python REPL, CLI, web service, GUI)
- `app` objects, which wrap our dag along with all the necessary information to dispatch and deploy it

Inject the need dependencies functions (here `get_wfs`, `chunk_waveforms`, `compute_fvs`, 
to create a `core_dag` that can be used to operate with and build tests with.

that we'll use to operate, and test use case (and "sub use cases") 
by running dag

```python
def test_src_to_model_outputs(dag):
    """A test that reflects the main uses of the dag"""
    model_outputs = dag(src_to_wf, data_src, chunker, featurizer, model)
    assert model_outputs
    # involve sub-dags too (closer to "unit tests")
    chks = dag[:'chks'](src_to_wf, data_src, chunker)
    assert chks
    fvs = dag['chks':'fvs'](chks, featurizer)
    assert fvs

# inject the "services" (dependency inject lingo) dag needs to do what you want
core_dag = inject_dependencies(dag, needed_concrete_functions)
# operated with that dag, and be able to run tests with it.
test_src_to_model_outputs(core_dag)
```

Make `app` objects, which wrap our dag along with all the necessary information 
to dispatch and deploy it.

```python
ws_app = mk_webservice_app(core_dag, **ws_wrapper_configs)
test_src_to_model_outputs(ws_app.ws_dag)  # test with the webservice dag

streamlit_app = mk_streamlit_app(core_dag, **streamlit_wrapper_configs)
test_src_to_model_outputs(streamlit_app.ws_dag)  # test with the gui

streamlit_app = mk_streamlit_app(core_dag, **streamlit_wrapper_configs)
test_src_to_model_outputs(streamlit_app.ws_dag)  # test with the gui
```

Being able to deploy (web, docker...) the apps so others can play with it:

```python
deploy_ws_to_web(ws_app, root_url, ...)
deploy_streamlit_app_to_web(streamlit_app, root_url, ...)
```

# Vision

Build up towards a framework/platform that would enable both better separation of concerns as well as alignment/communication
of concerns. A system that would allow
- each to agree on a goal (the use cases),
- have an exact definition of the components, their interfaces, and their relationships (the mesh/DAG)
- have a computable/automatic definition of "done" (the use cases tests)
- have a way to "deploy" the use cases to their target interfaces (CLI, webservice, GUI)
... so that everyone can work on their part with easier integration of what they do to the whole.


# Related
- architecture: https://github.com/i2mint/front/wiki/Front-Design-Notes
- User story test driven development: https://github.com/i2mint/front/wiki/Dated-Notes#ustdd-user-story-test-driven-development
- An earlier sprint proposal: https://github.com/i2mint/front/wiki/Dated-Notes#tw-2022-01-06

# <a id="dag-image"></a> `src_to_model_outputs.dot_digraph()`

<img width="367" alt="image" src="https://user-images.githubusercontent.com/1906276/230038562-1d6ce3c1-f496-465a-92dc-e46b91c3ea28.png">

