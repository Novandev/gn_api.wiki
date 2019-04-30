## Song Emotions
- [`POST` /song-emotions/]


### Song Emotions Response Information

When queried by the URL endpoints above, The 5 emotions percent in decimal format of a song will be returned in the response body as a JSON object. Each object includes the following information:

- anger
- fear
- joy
- sadness
- surprise

#### Example Song Emotions response

`
{
  "anger": 0.17771474332941883,
  "fear": 0.10931373285741239,
  "joy": 0.10823320304592757,
  "sadness": 0.3939631624724091,
  "surprise": 0.05257683244879963
}
`

## Similar Songs
- [`POST` /similar-songs/]