[Fragmentary Order (FRAGO)](https://www.google.com/search?sca_esv=e89fdb09d302f80a&rlz=1C1VDKB_enUS1176US1176&sxsrf=AE3TifPLuZGNrFR-y9c-tHimFdlOZE8Gdg%3A1763526838901&q=Fragmentary+Order+%28FRAGO%29&sa=X&ved=2ahUKEwj-k6O2sf2QAxVjSjABHUA6MI0QxccNegQIPhAB&mstk=AUtExfBtTsyl18VyhqwNUQu1OGEmby58AGhFOpzSfBTZmzFD_dtVvyNdBzE_drrqZ8f6V1EwT0N3cIKa73eyKR3FnQe65-ZS1RtDvn40DBKr09nZpY1yhRJf17x_wdRDiTy_e4TlkbxpRM1CcqZ5Lnu7HnUeGMdXwpB52BeVi8ojk2TeMaY&csui=3): A military directive used to change, modify, or execute a branch or sequel to a previously issued operation order. It allows for flexibility and can be issued in writing or orally.


***

#### Here is our 4th Quarter FRAGO:
- Shifting to NPU-based forecasting
- Baseline modeling:
	- ARIMA - probably won't be great
	- Naive Seasonal - probably will be better
	- Try: 
		- XGBoost, Random Forest, Facebook Prophet
- Target Variable
	- **Crime_Count**
	- Instead of "next hour", maybe create blocks/bins
		- 24/4 = 6 bins for hourly blocks
		- Daily counts
	- Multivariate time series?
		- "Exogenous variables"
			- Must have: 
				- Temporal (Hr, Day, Month, Holiday)
				- Contextual (semester? weekend?)
				- Spatial (NPU ID v 1-H Encode NPU)
				- Can we add in temperature or rain data?
	- Applications/Use Cases?
		- Student could look at forecasted risk by semester to decide where to move based on their School + NPU
		- Assists school district, legislators, LEO determine when an increased presence may be needed
* * * 
        - Future Updates or Improvements?
                - Track "high-risk" NPU's
                - Track consistency of prediction vs what actually happens. 
                   - This would require moving towards a LAMBDA infrastructure to include a streaming layer 

