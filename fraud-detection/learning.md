## Learning notes

- to learn things from the tutorial
- most of the modelling I know, just the part about making it production ready I dunno
- 

1. Libraries
imblearn
imblearn = imbalanced-learn, a library built specifically for the fraud         
  detection problem you already know — when one class has way fewer samples than  
  the other.
                                                                                  
  SMOTE (Synthetic Minority Over-sampling Technique) — instead of just duplicating
   fraud cases, it creates new synthetic fraud samples by interpolating between
  existing ones.                                                                  
                  
  Real fraud:    [A]  [B]  [C]
  After SMOTE:   [A] [A.5] [B] [B.5] [C]  ← new synthetic points between them     
                                                                                  
  You likely handled imbalance in your notebook with class_weight='balanced' —    
  SMOTE is an alternative approach that physically adds data points.


warnings
 import warnings / warnings.filterwarnings('ignore')
                                                                                  
  warnings is a built-in Python module. This line just silences non-critical 
  warning messages that sklearn/imblearn sometimes print — things like:           
                  
  UserWarning: Some classes do not have enough samples...                         
  ConvergenceWarning: lbfgs failed to converge...                                 
   
  They're not errors, just noisy. In a tutorial/learning context it's fine to     
  suppress them. In production you'd want to see them.
                                                                                  
  ---             
  That's it for imports. Ready to move to the next section?
