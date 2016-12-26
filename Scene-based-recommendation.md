##Solution for scene Recommendation
Currently, we movie trailers to be our video candidates which can not show the property of a scene. We investigate that MovieClip did the scene clips which might be more suitable for our analysis. Therefore, we can treat a clip as short movie and apply the same rating converting mechanism and spark als recommendation mentioned above. To combine the meta-data team’s work, they can analyze each clip to return a relevant recommendation list. In the end, we will have two recommendation lists, one from als and the other from meta-data team. We can simply join these two lists with an order:
 1. Intersected clips will go first class, meaning content relevant and most taste-likely user preferred. 
 1. Rest of recommendations can go random order

Moreover, we may need to add a “watch again”section since our rating mechanism is accumulative.
