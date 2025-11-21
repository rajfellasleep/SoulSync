# SoulSync

python classify_with_xgboost.py --images yoga_poses\test --model pose_cls_xgboost.joblib --out final_xgboost_predictions.csv        

python .\live_coach_xgboost.py --model .\pose_cls_xgboost.joblib --engine tflite --tflite .\movenet_thunder.tflite --mirror

