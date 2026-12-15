Hidden in the Concern — Writeup
Category: Steganography

1. Challenge Overview

The challenge provides a colour PNG image. The message is not visibly printed in the supplied image. Instead, it is encoded in a frequency-domain signal in the image's blue channel.

The intended recovery technique is to:
  1. isolate the blue channel,
  2. compute its two-dimensional Fourier transform,
  3. isolate one shifted frequency sideband,
  4. inverse-transform the isolated band,
  5. shift the sideband back to baseband,
  6. threshold the recovered magnitude using Otsu's method, and
  7. read the resulting binary text mask.

The challenge image is a lossless PNG. Avoid converting it to JPEG or otherwise recompressing it, as lossy compression can damage the frequency-domain signal.

2. Inspecting the Image

Start with the provided challenge image. It appears to be an ordinary colour photograph and does not directly display the flag.

Because the image is intended to contain a frequency-domain payload, visual inspection alone is not sufficient. The next step is to examine a colour channel in the frequency domain.

3. Extract the Blue Channel and Compute the Fourier Transform

The payload is encoded in the blue channel. Load the image, convert it to RGB if needed, and extract channel index 2:

    blue = rgb[:, :, 2]

Then compute the two-dimensional FFT and shift the zero-frequency component to the centre of the spectrum:

    spectrum = np.fft.fftshift(np.fft.fft2(blue))

The FFT represents the image as a combination of spatial frequencies. The shift makes it easier to locate and select a band offset from the centre.

4. Isolate the Encoded Frequency Sideband

The encoder uses a horizontal carrier with frequency bin 170. The solver isolates an elliptical region centred at the positive horizontal offset of 170 from the spectrum centre. The ellipse has horizontal radius 75 and vertical radius 145.

In the solver, the mask is defined as:

    sideband = (((xx - (cx + 170)) / 75) ** 2
                + ((yy - cy) / 145) ** 2) <= 1.0

Here, (cx, cy) is the centre of the shifted FFT spectrum. The mask selects only the specified elliptical sideband. Multiplying the spectrum by the mask removes the other frequency components from the reconstruction:

    isolated = spectrum * sideband

This focuses the recovery on the band carrying the message rather than the overall image content.

5. Inverse Transform and Shift the Sideband to Baseband

Perform the inverse FFT on the isolated frequency band:

    band_image = np.fft.ifft2(np.fft.ifftshift(isolated))

The isolated band is still offset from the origin by the carrier frequency. To bring its information back to baseband, multiply by a complex exponential corresponding to the negative carrier:

    x = np.arange(w)[None, :]
    baseband = band_image * np.exp(-2j * np.pi * 170 * x / w)

This demodulation step removes the carrier offset. The magnitude of the resulting complex array represents the recovered payload strength:

    magnitude = np.abs(baseband)

The magnitude is used rather than the complex phase so the text can be recovered as a brightness mask.

6. Normalize the Recovered Magnitude

The raw magnitude values have a range that is not convenient for thresholding. The solver scales the values based on percentiles:

    low, high = np.percentile(magnitude, [1.0, 99.8])
    normalized = np.clip(
        (magnitude - low) / (high - low + 1e-12),
        0,
        1
    )

The lower and upper percentiles reduce the influence of extreme values and make the recovered signal suitable for thresholding. The small epsilon prevents division by zero.

7. Apply Otsu Thresholding

Otsu's method automatically chooses a threshold separating the two classes in a grayscale histogram. It evaluates the histogram's possible thresholds and selects the one that maximizes between-class variance.

The solver creates a 256-bin histogram of the normalized magnitude, computes the cumulative class probabilities and means, and calculates the between-class variance for each threshold. The threshold corresponding to the maximum variance is selected.

The binary mask is then formed by comparing each normalized pixel to the threshold:

    text_mask = normalized > threshold

Pixels above the threshold become white in the mask; the rest become black. This produces the binary text image.

8. Read the Recovered Text

The solver outputs two files:
  - recovered.png: the recovered mask rendered as black text over the original colour image.
  - recovered_mask.png: the standalone binary mask.

The recovered text is arranged in two lines. Reading the characters and joining the lines yields:

    L3mon{f0urier_f0r_th3_w!n}

The line break in the image is only a presentation split; it is not part of the flag.

9. Reproduction Commands

The solver requires Python with NumPy and Pillow installed:

    pip install numpy pillow

Run the recovery script against the challenge image:

    python solve.py challenge.png

The solver writes recovered.png and recovered_mask.png in the current working directory.

10. Flag Verification

The flag recovered from the frequency-domain image is:

    L3mon{f0urier_f0r_th3_w!n}

The challenge encoder source associated with the working prototype defines the same flag string as its default value:

    FLAG_DEFAULT = "L3mon{f0urier_f0r_th3_w!n}"

The recovered text therefore matches the encoder's configured flag.

FINAL FLAG

    L3mon{f0urier_f0r_th3_w!n}
