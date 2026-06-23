# Generative-AI-in-European-Higher-Education
Analysis of perceptions and governance of generative AI in European higher education institutions
import pandas as pd
import statsmodels.api as sm

X = survey[['trust_AI','training']]
y = survey['adoption']

model = sm.OLS(y, X).fit()

print(model.summary())
