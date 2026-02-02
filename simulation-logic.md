---------------------------------------------------------------------------
ImportError                               Traceback (most recent call last)
Cell In[3], line 49
     40 display(model_data.head())
     42 # --- STEP 2: DEFINE THE NETWORK STRUCTURE (The DAG) ---
     43 # This is where we draw the arrows based on our logic.
     44 # Structure: 
     45 #   [Churn Level] ----> [Crash Prediction]
     46 #   [Security Status] -> [Crash Prediction]
     47 #   [Test Quality] ----> [Crash Prediction]
---> 49 model = BayesianNetwork([
     50     ('churn_level', 'crash_prediction'),
     51     ('security_status', 'crash_prediction'),
     52     ('test_quality', 'crash_prediction')
     53 ])
     55 print("✅ Network Structure Defined.")
     57 # --- STEP 3: TRAIN THE MODEL (Learn from History) ---
     58 # We use Maximum Likelihood to learn the probabilities from your 1000 rows

File C:\ProgramData\miniconda3\envs\abhi_zeiss\lib\site-packages\pgmpy\models\BayesianNetwork.py:3, in BayesianNetwork.__init__(self, ebunch, latents, lavaan_str, dagitty_str)
      2 def __init__(self, ebunch=None, latents=set(), lavaan_str=None, dagitty_str=None):
----> 3     raise ImportError(
      4         "BayesianNetwork has been deprecated. Please use DiscreteBayesianNetwork instead."
      5     )

ImportError: BayesianNetwork has been deprecated. Please use DiscreteBayesianNetwork instead.