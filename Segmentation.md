**Full-text segmentation issues**
1. ID'ing number of words per line -- survey of character segmentation techniques, Casey et al (1996) [PDF](https://drive.google.com/open?id=0BzYXwhMB5cbaLVVfeVNGazlmalU) (old, but may be helpful)
2. "noisy" images (esp older subjects) -- Pintus et al (2014) [PDF](https://drive.google.com/file/d/0BzYXwhMB5cbaLW84a0FpaHd2ZlU/view ) addresses this
3. RTL tokenization/concatenation for Cairo Geniza

**Word tokenization** (from Hugh DCW doc):
1. The generally columnar nature of the DCW data ensures that tokenization of the text for each line transcription into one or more whitespace-separated words is logically valid. This is not guaranteed to be true for other projects.
2. Each line transcription in a particular line transcription group is tokenized into a left-to-right ordered sequence of whitespace-separated words.
3. It is assumed that the token at each position in the sequence for every line transcription in a line transcription group corresponds to the same word in the original subject text. This is related to 4i).
4. Within each line transcription group, the text strings that correspond to each token position are assembled into sequences that are ordered according to the frequency of occurrence of the token in the sequence i.e. the most common transcription of the word in that position, on that line will appear at the beginning of the sequence with less frequent transcriptions (generally typos, but other pathologies have been observed) are relegated to higher positions.
5. Accordingly, the consensus line transcription for each group of line transcriptions is the left-to-right concatenation of the first element in each sequence of word tokens for that group.

