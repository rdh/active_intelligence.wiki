## Reference

### Background
* [A quick tutorial to AWS Transcribe with Python](https://towardsdatascience.com/a-quick-tutorial-to-aws-transcribe-with-python-53bbf6605a55)
* [Partitioning speakers (diarization)](https://docs.aws.amazon.com/transcribe/latest/dg/diarization.html)
* [Example diarization output](https://docs.aws.amazon.com/transcribe/latest/dg/diarization-output-batch.html)

### Code

* [#start_transcription_job](https://docs.aws.amazon.com/sdk-for-ruby/v3/api/Aws/TranscribeService/Client.html#start_transcription_job-instance_method)
* [#get_transcription_job](https://docs.aws.amazon.com/sdk-for-ruby/v3/api/Aws/TranscribeService/Client.html#get_transcription_job-instance_method)

### Config
* [Management Console](https://us-east-2.console.aws.amazon.com/transcribe/home?region=us-east-2#getStarted)

## How To

### Use Diarization

#### Config

Something like this in `config/ai/asr.yml`:
```yaml
aws: &aws
  adapter: aws
  access_key_id: <%= ENV.fetch('AWS_ACCESS_KEY_ID') %>
  secret_access_key: <%= ENV.fetch('AWS_SECRET_ACCESS_KEY') %>
  region: <%= ENV.fetch('AWS_REGION') %>
  bucket: <%= ENV.fetch('AWS_TRANSCRIBE_BUCKET') %>
  folder: <%= ENV.fetch('AWS_TRANSCRIBE_FOLDER') %>
  language_code: en-US

aws_diarization: &aws_diarization
  <<: *aws
  settings:
    show_speaker_labels: true
    max_speaker_labels: 10

```

#### Code
```
path = 'spec/data/audio/ebn.wav'
adapter = ActiveIntelligence::ASR::Config.new.adapter(:aws_diarization)
json = adapter.transcribe(path, raw: true)
File.write('spec/dummy/tmp/diarization.json', JSON.pretty_generate(json))
```

