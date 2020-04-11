# Example Code

<pre><code>
import dlib
import cv2 #openCV library

#dlib에 있는 정면 얼굴 검출기로 입력 사진 img에서 얼굴을 검출하여 faces로 반환
face_detector=dlib.get_frontal_face_detector()
img=cv2.imread(“harry.jpg”)
faces=face_detector(img)

#결과출력&이미지 해당 검출 부분들을 빨간색(bgr 순)박스로 표시(굵기 2)
print(“{} faces are detected.”.format(len(faces)))
for f in faces:
print(“left,top.right,bottom:”,f.left(),f.top(),f.right(),f.bottom())
cv2.rectangle(img,(f.left(),f.top()),(f.right(),f.bottom()),(0,0,255),2)

win=dlib.image_window()
win.se_image(img)
win.add_overlay(faces)
cv2.imwrite(“output.jpg”,img) #결과를 output.jpg로 저장
</pre></code>

<img width="436" alt="스크린샷 2019-06-04 오후 7 00 59" src="https://user-images.githubusercontent.com/33092371/58870802-d6319e00-86fb-11e9-9d56-153325da21d0.png">