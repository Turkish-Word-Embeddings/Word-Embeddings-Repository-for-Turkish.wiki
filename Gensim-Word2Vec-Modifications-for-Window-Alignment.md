As of March 14th, 2023, the [Gensim Word2Vec](https://radimrehurek.com/gensim/models/word2vec.html) implementation does not support left or right-aligned windows. This means that we can only use centered windows where n words are taken from both the left and right neighbors of the current word. The Word2Vec class in Gensim takes the window size n as a parameter called window. To compare the performance of left and right-aligned implementations, we made some modifications to the Gensim architecture. In order to be able to reproduce our results using Gensim, you can follow the steps below:

* In `gensim.models.Word2Vec`, add a new parameter called `window_alignment` to the constructor of `Word2Vec` class and update the documentation accordingly:
```python
class Word2Vec(utils.SaveLoad):
    def __init__(
            self, sentences=None, corpus_file=None, vector_size=100, alpha=0.025, window=5, min_count=5,
            max_vocab_size=None, sample=1e-3, seed=1, workers=3, min_alpha=0.0001,
            sg=0, hs=0, negative=5, ns_exponent=0.75, cbow_mean=1, hashfxn=hash, epochs=5, null_word=0,
            trim_rule=None, sorted_vocab=1, batch_words=MAX_WORDS_IN_BATCH, compute_loss=False, callbacks=(),
            comment=None, max_final_vocab=None, shrink_windows=True, window_alignment=0
        ):
        """
        ...

        window_alignment: int, optional
            When window parameter is set to -1, only the left context of the current word is used for training. For instance, if the window size is set 
            to 10, only the first 10 words on the left of the current word will be used. On the other hand, when window is set to 1, only the right 
            context of the current word will be used. If window is set to 0, both the left and right context of the current word is used, that is, if 
            window is set to 5, 5 words are used from both the left and right contexts, adding up to a total of 10 words.

        ...
        """
``` 

* In `gensim.models.word2vec_inner.pyx`, add the new parameter `window_alignment` to function `train_batch_sg`.
```python
def train_batch_sg(model, sentences, alpha, _work, compute_loss, window_alignment):
    """Update skip-gram model by training on a batch of sentences.

    Called internally from :meth:`~gensim.models.word2vec.Word2Vec.train`.

    Parameters
    ----------
    model : :class:`~gensim.models.word2Vec.Word2Vec`
        The Word2Vec model instance to train.
    sentences : iterable of list of str
        The corpus used to train the model.
    alpha : float
        The learning rate
    _work : np.ndarray
        Private working memory for each worker.
    compute_loss : bool
        Whether or not the training loss should be computed in this batch.
    window_alignment: int
        If -1, left-aligned context. If 1, right-aligned context. If 0, centered alignment. 

    Returns
    -------
    int
        Number of words in the vocabulary actually used for training (They already existed in the vocabulary
        and were not discarded by negative sampling).

    """
```
* In `gensim.models.Word2Vec`, give `self.window_alignment` as an argument to the function.
```python
tally += train_batch_sg(self, sentences, alpha, work, self.compute_loss, self.window_alignment)
``` 