# Execution method using terminal

## The following should be done first.

<pre><code>
python video_facial_landmarks.py \
	--shape-predictor shape_predictor_68_face_landmarks.dat 
python video_facial_landmarks.py --shape-predictor shape_predictor_68_face_landmarks.dat --picamera 1 

</code></pre>

---

<pre><code>
# initialize dlib's face detector (HOG-based) and then create
# the facial landmark predictor
print("[INFO] loading facial landmark predictor...")
detector = dlib.get_frontal_face_detector()
predictor = dlib.shape_predictor(args["shape_predictor"])

initialize the video stream and allow the cammera sensor to warmup

print("[INFO] camera sensor warming up...")
vs = VideoStream(usePiCamera=args["picamera"] > 0).start()
time.sleep(2.0)

</code></pre>

<pre><code>
 # loop over the face detections
    for rect in rects:
        # determine the facial landmarks for the face region, then
        # convert the facial landmark (x, y)-coordinates to a NumPy
        # array
        shape = predictor(gray, rect)
        shape = face_utils.shape_to_np(shape)

        (x, y, w, h) = face_utils.rect_to_bb(rect)
        cv2.rectangle(frame, (x, y), (x + w, y + h), (0, 255, 0), 2)
        i=0
        cv2.putText(frame, "Hearts #{}".format(i + 1), (x - 10, y - 10),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.5, (0, 255, 0), 2)
        # loop over the (x, y)-coordinates for the facial landmarks
        # and draw them on the image
        for (x, y) in shape:
            cv2.circle(frame, (x, y), 1, (0, 0, 255), -1)

</code></pre>

<pre><code>
def shape_to_np(shape, dtype="int"):
	# initialize the list of (x, y)-coordinates
	coords = np.zeros((shape.num_parts, 2), dtype=dtype)

    # loop over all facial landmarks and convert them
    # to a 2-tuple of (x, y)-coordinates
    for i in range(0, shape.num_parts):
    	coords[i] = (shape.part(i).x, shape.part(i).y)
    
    # return the list of (x, y)-coordinates
    return coords

</code></pre>

<pre><code>
args = vars(ap.parse_args())

initialize dlib's face detector (HOG-based) and then create

the facial landmark predictor

print("[INFO] loading facial landmark predictor...")
detector = dlib.get_frontal_face_detector()
predictor = dlib.shape_predictor(args["shape_predictor"])

initialize the video stream and allow the cammera sensor to warmup

print("[INFO] camera sensor warming up...")
vs = VideoStream(usePiCamera=args["picamera"] > 0).start()
time.sleep(2.0)

load the watermark image, making sure we retain the 4th channel

which contains the alpha transparency

loop over the frames from the video stream

while True:

grab the frame from the threaded video stream, resize it to

have a maximum width of 400 pixels, and convert it to

grayscale

    frame = vs.read()
    frame = imutils.resize(frame, width=800)
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

    # detect faces in the grayscale frame
    rects = detector(gray, 0)
    
    # loop over the face detections
    for rect in rects:
        # determine the facial landmarks for the face region, then
        # convert the facial landmark (x, y)-coordinates to a NumPy
        # array
        shape = predictor(gray, rect)
        shape = face_utils.shape_to_np(shape)
    
        (x, y, w, h) = face_utils.rect_to_bb(rect)
        cv2.rectangle(frame, (x, y), (x + w, y + h), (0, 255, 0), 2)
        i=0
        cv2.putText(frame, "Hearts #{}".format(i + 1), (x - 10, y - 10),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.5, (0, 255, 0), 2)
        # loop over the (x, y)-coordinates for the facial landmarks
        # and draw them on the image
    
        for (x, y) in shape:
            cv2.circle(frame, (x, y), 1, (0, 0, 255), -1)
            cv2.putText(frame,str(i+1),(x-10,y-10),cv2.FONT_HERSHEY_SIMPLEX,0.35,(0,0,255),1)
    
            (j,k)=FACIAL_LANDMARKS_IDXS["jaw"]
    
            #(col) jaw 9 to nose 28
            pts=shape[j:k]
            #(row) jaw 4 to jaw 14
           # print("(row)Jaw landmark 4 :"+pts+"Jaw landmark 14 :"+pts)

</code></pre>
