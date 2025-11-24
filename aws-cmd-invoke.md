aws lambda invoke \
    --function-name hellolamda \
    --payload '"hellolamda"' \
    --cli-binary-format raw-in-base64-out \
    output.json