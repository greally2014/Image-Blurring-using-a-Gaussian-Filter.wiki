A Fourier Transform takes the spacial domain of an image and returns its frequency domain. The spacial domain
of an image is a function of intensity versus position.  The position component gives the location of the pixel
and the intensity component gives the intensity of the colour component of the pixel (gray-scale / red / green/ blue).
The frequency domain shows all of the different frequency componets that make up the image.

A Gaussian Filter is then applied to this frequency domain.  This filter will only allow specific frequencies
through.  Depending on the cutoff points assigned to the filter we can manipulate the image in specific ways.
Eliminating high frequency components will remove the 'detail' from the image.  Edges and corners for example,
would be less defined.  Eliminating low frequency components would be remoing 'smoothness' from the image.
This would blur the image.