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
visualization objects (such as `dag.dot_digraph()`) or dag's where we injected the 
- functions needed (here `get_wfs`, `chunk_waveforms`, `compute_fvs`, and `model_outputs`) 
to carry out or test use case in various environments (python REPL, CLI, web service, GUI)
- `app` objects, which wrap our dag along with all the necessary information to dispatch and deploy it 