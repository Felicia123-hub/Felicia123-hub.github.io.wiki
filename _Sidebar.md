<!DOCTYPE html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Đánh giá Chất lượng Giấc ngủ</title>
    <script src="https://cdn.tailwindcss.com/3.4.16"></script>
    <script>
      tailwind.config = {
        theme: {
          extend: {
            colors: {
              primary: "#1B2B4B",
              secondary: "#6B4E71",
              lightblue: "#A9C7E5",
            },
            borderRadius: {
              none: "0px",
              sm: "4px",
              DEFAULT: "8px",
              md: "12px",
              lg: "16px",
              xl: "20px",
              "2xl": "24px",
              "3xl": "32px",
              full: "9999px",
              button: "8px",
            },
          },
        },
      };
    </script>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Pacifico&display=swap"
      rel="stylesheet"
    />
    <link
      href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;500;600;700&display=swap"
      rel="stylesheet"
    />
    <link
      rel="stylesheet"
      href="https://cdnjs.cloudflare.com/ajax/libs/remixicon/4.6.0/remixicon.min.css"
    />
    <style>
      :where([class^="ri-"])::before { content: "\f3c2"; }
      body {
      font-family: 'Montserrat', sans-serif;
      color: #333;
      background-color: #f9fafc;
      }
      .progress-bar {
      transition: width 0.3s ease;
      }
      input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      width: 100%;
      height: 6px;
      background: #e2e8f0;
      border-radius: 5px;
      outline: none;
      }
      input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 18px;
      height: 18px;
      background: #1B2B4B;
      border-radius: 50%;
      cursor: pointer;
      }
      input[type="range"]::-moz-range-thumb {
      width: 18px;
      height: 18px;
      background: #1B2B4B;
      border-radius: 50%;
      cursor: pointer;
      border: none;
      }
      .custom-radio input[type="radio"] {
      display: none;
      }
      .custom-radio .radio-mark {
      display: inline-block;
      width: 20px;
      height: 20px;
      border-radius: 50%;
      border: 2px solid #cbd5e1;
      position: relative;
      margin-right: 8px;
      transition: all 0.2s ease;
      }
      .custom-radio input[type="radio"]:checked + .radio-mark {
      border-color: #1B2B4B;
      }
      .custom-radio input[type="radio"]:checked + .radio-mark:after {
      content: '';
      position: absolute;
      width: 10px;
      height: 10px;
      background: #1B2B4B;
      border-radius: 50%;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      }
      .custom-checkbox input[type="checkbox"] {
      display: none;
      }
      .custom-checkbox .checkbox-mark {
      display: inline-block;
      width: 20px;
      height: 20px;
      border-radius: 4px;
      border: 2px solid #cbd5e1;
      position: relative;
      margin-right: 8px;
      transition: all 0.2s ease;
      }
      .custom-checkbox input[type="checkbox"]:checked + .checkbox-mark {
      background-color: #1B2B4B;
      border-color: #1B2B4B;
      }
      .custom-checkbox input[type="checkbox"]:checked + .checkbox-mark:after {
      content: '';
      position: absolute;
      width: 5px;
      height: 10px;
      border: solid white;
      border-width: 0 2px 2px 0;
      top: 3px;
      left: 6px;
      transform: rotate(45deg);
      }
      .toggle-switch {
      position: relative;
      display: inline-block;
      width: 44px;
      height: 24px;
      }
      .toggle-switch input {
      opacity: 0;
      width: 0;
      height: 0;
      }
      .toggle-slider {
      position: absolute;
      cursor: pointer;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background-color: #cbd5e1;
      transition: .4s;
      border-radius: 24px;
      }
      .toggle-slider:before {
      position: absolute;
      content: "";
      height: 18px;
      width: 18px;
      left: 3px;
      bottom: 3px;
      background-color: white;
      transition: .4s;
      border-radius: 50%;
      }
      input:checked + .toggle-slider {
      background-color: #1B2B4B;
      }
      input:checked + .toggle-slider:before {
      transform: translateX(20px);
      }
      .nav-link {
      position: relative;
      }
      .nav-link::after {
      content: '';
      position: absolute;
      width: 0;
      height: 2px;
      bottom: -2px;
      left: 0;
      background-color: #A9C7E5;
      transition: width 0.3s ease;
      }
      .nav-link:hover::after, .nav-link.active::after {
      width: 100%;
      }
      .question-container {
      display: none;
      }
      .question-container.active {
      display: block;
      }
      .result-section {
      display: none;
      }
    </style>
  </head>
  <body>
    <!-- Header Navigation -->
    <header class="bg-primary text-white shadow-md">
      <div class="container mx-auto px-4 py-3">
        <div class="flex justify-between items-center">
          <div class="flex items-center">
            <a
              href="https://readdy.ai/home/b380f0ce-552a-48af-8418-8add9b7b518e/57f9dbfc-02c2-4017-a79e-1c71dd711e1b"
              data-readdy="true"
              class="flex items-center"
            >
              <div class="w-10 h-10 flex items-center justify-center mr-2">
                <i class="ri-moon-fill ri-2x text-lightblue"></i>
              </div>
              <h1 class="text-xl font-['Pacifico'] text-lightblue">
                SleepWell
              </h1>
            </a>
          </div>
          <nav class="hidden md:flex space-x-8">
            <a
              href="https://readdy.ai/home/b380f0ce-552a-48af-8418-8add9b7b518e/57f9dbfc-02c2-4017-a79e-1c71dd711e1b"
              data-readdy="true"
              class="nav-link py-2 text-white hover:text-lightblue transition duration-300"
              >Trang chủ</a
            >
            <a
              href="#"
              class="nav-link active py-2 text-lightblue hover:text-lightblue transition duration-300"
              >Đánh giá Giấc ngủ</a
            >
            <a
              href="https://readdy.ai/home/b380f0ce-552a-48af-8418-8add9b7b518e/af5e2fff-46bf-43a1-97a4-28e568e514e8"
              data-readdy="true"
              class="nav-link py-2 text-white hover:text-lightblue transition duration-300"
              >Tư vấn AI</a
            >
          </nav>
          <div class="md:hidden w-8 h-8 flex items-center justify-center">
            <i class="ri-menu-line ri-2x text-white"></i>
          </div>
        </div>
      </div>
    </header>
    <!-- Main Content -->
    <main>
      <!-- Introduction Banner -->
      <section
        class="bg-gradient-to-r from-primary to-secondary text-white py-12"
      >
        <div class="container mx-auto px-4">
          <div class="flex flex-col md:flex-row items-center">
            <div class="md:w-1/2 mb-8 md:mb-0">
              <h1 class="text-3xl md:text-4xl font-bold mb-4">
                Đánh giá Chất lượng Giấc ngủ
              </h1>
              <p class="text-lg mb-6">
                Bài đánh giá khoa học giúp bạn hiểu rõ tình trạng giấc ngủ hiện
                tại và nhận được lời khuyên cá nhân hóa để cải thiện chất lượng
                giấc ngủ.
              </p>
              <div class="flex items-center mb-6">
                <div
                  class="w-10 h-10 flex items-center justify-center mr-3 bg-white bg-opacity-20 rounded-full"
                >
                  <i class="ri-time-line ri-lg text-white"></i>
                </div>
                <span>Thời gian hoàn thành: khoảng 5-7 phút</span>
              </div>
              <a
                href="#assessment-form"
                class="inline-block bg-white text-primary font-semibold px-6 py-3 !rounded-button whitespace-nowrap hover:bg-opacity-90 transition duration-300"
                >Bắt đầu đánh giá</a
              >
            </div>
            <div class="md:w-1/2 flex justify-center">
              <img
                src="https://readdy.ai/api/search-image?query=Peaceful%2520sleeping%2520person%2520with%2520calm%2520expression%252C%2520surrounded%2520by%2520soft%2520blue%2520light%2520and%2520stars%252C%2520representing%2520healthy%2520sleep%2520quality%252C%2520digital%2520illustration%2520with%2520smooth%2520gradients%2520and%2520dreamy%2520atmosphere&width=500&height=400&seq=1&orientation=landscape"
                alt="Đánh giá giấc ngủ"
                class="rounded-lg shadow-lg max-w-full h-auto"
              />
            </div>
          </div>
        </div>
      </section>
      <!-- Assessment Form -->
      <section id="assessment-form" class="py-12">
        <div class="container mx-auto px-4 max-w-4xl">
          <div class="bg-white rounded-xl shadow-lg p-6 md:p-8">
            <!-- Progress Bar -->
            <div class="mb-8">
              <div class="flex justify-between mb-2">
                <span
                  class="text-sm font-medium text-gray-600"
                  id="progress-text"
                  >Phần 1/4: Thời lượng giấc ngủ</span
                >
                <span
                  class="text-sm font-medium text-gray-600"
                  id="progress-percentage"
                  >25%</span
                >
              </div>
              <div class="w-full bg-gray-200 rounded-full h-2.5">
                <div
                  class="progress-bar bg-primary h-2.5 rounded-full"
                  style="width: 25%"
                ></div>
              </div>
              <div class="flex justify-between mt-2">
                <span class="text-xs text-gray-500">Bắt đầu</span>
                <span class="text-xs text-gray-500">Hoàn thành</span>
              </div>
            </div>
            <!-- Question Sections -->
            <form id="sleep-assessment">
              <!-- Section 1: Sleep Duration -->
              <div class="question-container active" id="section-1">
                <h2 class="text-2xl font-semibold text-primary mb-6">
                  Thời lượng giấc ngủ
                </h2>
                <div class="mb-8">
                  <label class="block text-gray-700 font-medium mb-2"
                    >1. Bạn thường đi ngủ vào khoảng thời gian nào trong
                    ngày?</label
                  >
                  <div class="space-y-3 mt-2">
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="bedtime" value="1" />
                      <span class="radio-mark"></span>
                      <span>Trước 22:00</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="bedtime" value="2" />
                      <span class="radio-mark"></span>
                      <span>22:00 - 23:00</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="bedtime" value="3" />
                      <span class="radio-mark"></span>
                      <span>23:00 - 00:00</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="bedtime" value="4" />
                      <span class="radio-mark"></span>
                      <span>Sau 00:00</span>
                    </label>
                  </div>
                </div>
                <div class="mb-8">
                  <label class="block text-gray-700 font-medium mb-2"
                    >2. Trung bình một đêm bạn ngủ được khoảng bao nhiêu
                    tiếng?</label
                  >
                  <div class="space-y-3 mt-2">
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="sleep-duration" value="1" />
                      <span class="radio-mark"></span>
                      <span>Dưới 5 tiếng</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="sleep-duration" value="2" />
                      <span class="radio-mark"></span>
                      <span>5 - 6 tiếng</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="sleep-duration" value="3" />
                      <span class="radio-mark"></span>
                      <span>7 - 8 tiếng</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="sleep-duration" value="4" />
                      <span class="radio-mark"></span>
                      <span>Trên 8 tiếng</span>
                    </label>
                  </div>
                </div>
                <div class="mb-8">
                  <label class="block text-gray-700 font-medium mb-2"
                    >3. Bạn có cảm thấy khó khăn khi đi vào giấc ngủ
                    không?</label
                  >
                  <div class="space-y-3 mt-2">
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="sleep-difficulty" value="1" />
                      <span class="radio-mark"></span>
                      <span>Rất khó ngủ (mỗi tối)</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="sleep-difficulty" value="2" />
                      <span class="radio-mark"></span>
                      <span>Khá thường xuyên (3–4 lần/tuần)</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="sleep-difficulty" value="3" />
                      <span class="radio-mark"></span>
                      <span>Thỉnh thoảng (1–2 lần/tuần)</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="sleep-difficulty" value="4" />
                      <span class="radio-mark"></span>
                      <span>Không bao giờ</span>
                    </label>
                  </div>
                </div>
                <div class="mb-8">
                  <label class="block text-gray-700 font-medium mb-2"
                    >4. Thời gian ngủ của bạn có thay đổi nhiều giữa ngày trong
                    tuần và cuối tuần không?</label
                  >
                  <div class="space-y-3 mt-2">
                    <label class="flex items-center custom-radio">
                      <input
                        type="radio"
                        name="sleep-schedule-difference"
                        value="1"
                      />
                      <span class="radio-mark"></span>
                      <span>Không thay đổi (chênh lệch dưới 1 giờ)</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input
                        type="radio"
                        name="sleep-schedule-difference"
                        value="2"
                      />
                      <span class="radio-mark"></span>
                      <span>Thay đổi nhẹ (chênh lệch 1-2 giờ)</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input
                        type="radio"
                        name="sleep-schedule-difference"
                        value="3"
                      />
                      <span class="radio-mark"></span>
                      <span>Thay đổi đáng kể (chênh lệch 2-4 giờ)</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input
                        type="radio"
                        name="sleep-schedule-difference"
                        value="4"
                      />
                      <span class="radio-mark"></span>
                      <span>Thay đổi nhiều (chênh lệch trên 4 giờ)</span>
                    </label>
                  </div>
                </div>
                <div class="flex justify-between mt-10">
                  <button
                    type="button"
                    class="text-gray-500 flex items-center !rounded-button whitespace-nowrap opacity-50 cursor-not-allowed"
                  >
                    <div class="w-5 h-5 flex items-center justify-center mr-1">
                      <i class="ri-arrow-left-line"></i>
                    </div>
                    Quay lại
                  </button>
                  <button
                    type="button"
                    class="bg-primary text-white font-semibold px-6 py-3 !rounded-button whitespace-nowrap hover:bg-opacity-90 transition duration-300 next-btn"
                    data-next="section-2"
                  >
                    Tiếp tục
                    <div
                      class="w-5 h-5 flex items-center justify-center ml-1 inline-block"
                    >
                      <i class="ri-arrow-right-line"></i>
                    </div>
                  </button>
                </div>
              </div>
              <!-- Section 2: Sleep Quality -->
              <div class="question-container" id="section-2">
                <h2 class="text-2xl font-semibold text-primary mb-6">
                  Chất lượng giấc ngủ
                </h2>
                <div class="mb-8">
                  <label class="block text-gray-700 font-medium mb-2"
                    >5. Bạn mất bao lâu để đi vào giấc ngủ sau khi lên
                    giường?</label
                  >
                  <div class="space-y-3 mt-2">
                    <label class="flex items-center custom-radio">
                      <input
                        type="radio"
                        name="time-to-fall-asleep"
                        value="1"
                      />
                      <span class="radio-mark"></span>
                      <span>Dưới 15 phút</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input
                        type="radio"
                        name="time-to-fall-asleep"
                        value="2"
                      />
                      <span class="radio-mark"></span>
                      <span>15-30 phút</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input
                        type="radio"
                        name="time-to-fall-asleep"
                        value="3"
                      />
                      <span class="radio-mark"></span>
                      <span>30-60 phút</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input
                        type="radio"
                        name="time-to-fall-asleep"
                        value="4"
                      />
                      <span class="radio-mark"></span>
                      <span>Trên 60 phút</span>
                    </label>
                  </div>
                </div>
                <div class="mb-8">
                  <label class="block text-gray-700 font-medium mb-2"
                    >6. Bạn đánh giá chất lượng giấc ngủ của mình như thế
                    nào?</label
                  >
                  <div class="flex items-center gap-4 mb-2">
                    <span class="text-gray-600 w-8 text-center">Kém</span>
                    <div class="flex-1">
                      <input
                        type="range"
                        min="1"
                        max="10"
                        value="5"
                        class="w-full"
                        id="sleep-quality"
                      />
                    </div>
                    <span class="text-gray-600">Tốt</span>
                  </div>
                  <div class="text-center mt-2">
                    <span
                      class="text-gray-700 font-medium"
                      id="sleep-quality-value"
                      >5/10</span
                    >
                  </div>
                </div>
                <div class="mb-8">
                  <label class="block text-gray-700 font-medium mb-2"
                    >7. Bạn có cảm thấy mệt mỏi vào ban ngày do thiếu ngủ
                    không?</label
                  >
                  <div class="space-y-3 mt-2">
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="daytime-tiredness" value="1" />
                      <span class="radio-mark"></span>
                      <span>Không bao giờ</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="daytime-tiredness" value="2" />
                      <span class="radio-mark"></span>
                      <span>Đôi khi</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="daytime-tiredness" value="3" />
                      <span class="radio-mark"></span>
                      <span>Thường xuyên</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="daytime-tiredness" value="4" />
                      <span class="radio-mark"></span>
                      <span>Hầu như mỗi ngày</span>
                    </label>
                  </div>
                </div>
                <div class="flex justify-between mt-10">
                  <button
                    type="button"
                    class="text-gray-500 flex items-center !rounded-button whitespace-nowrap hover:text-primary transition duration-300 prev-btn"
                    data-prev="section-1"
                  >
                    <div class="w-5 h-5 flex items-center justify-center mr-1">
                      <i class="ri-arrow-left-line"></i>
                    </div>
                    Quay lại
                  </button>
                  <button
                    type="button"
                    class="bg-primary text-white font-semibold px-6 py-3 !rounded-button whitespace-nowrap hover:bg-opacity-90 transition duration-300 next-btn"
                    data-next="section-3"
                  >
                    Tiếp tục
                    <div
                      class="w-5 h-5 flex items-center justify-center ml-1 inline-block"
                    >
                      <i class="ri-arrow-right-line"></i>
                    </div>
                  </button>
                </div>
              </div>
              <!-- Section 3: Sleep Habits -->
              <div class="question-container" id="section-3">
                <h2 class="text-2xl font-semibold text-primary mb-6">
                  Thói quen trước khi ngủ
                </h2>
                <div class="mb-8">
                  <label class="block text-gray-700 font-medium mb-2"
                    >8. Bạn thường làm gì trong vòng 1 giờ trước khi đi ngủ?
                    (Chọn tất cả các phương án phù hợp)</label
                  >
                  <div class="space-y-3 mt-2">
                    <label class="flex items-center custom-checkbox">
                      <input
                        type="checkbox"
                        name="pre-sleep-activities"
                        value="phone"
                      />
                      <span class="checkbox-mark"></span>
                      <span>Sử dụng điện thoại/máy tính bảng</span>
                    </label>
                    <label class="flex items-center custom-checkbox">
                      <input
                        type="checkbox"
                        name="pre-sleep-activities"
                        value="tv"
                      />
                      <span class="checkbox-mark"></span>
                      <span>Xem TV</span>
                    </label>
                    <label class="flex items-center custom-checkbox">
                      <input
                        type="checkbox"
                        name="pre-sleep-activities"
                        value="study"
                      />
                      <span class="checkbox-mark"></span>
                      <span>Học bài</span>
                    </label>
                    <label class="flex items-center custom-checkbox">
                      <input
                        type="checkbox"
                        name="pre-sleep-activities"
                        value="reading"
                      />
                      <span class="checkbox-mark"></span>
                      <span>Đọc sách</span>
                    </label>
                    <label class="flex items-center custom-checkbox">
                      <input
                        type="checkbox"
                        name="pre-sleep-activities"
                        value="meditation"
                      />
                      <span class="checkbox-mark"></span>
                      <span>Thiền/thư giãn</span>
                    </label>
                    <label class="flex items-center custom-checkbox">
                      <input
                        type="checkbox"
                        name="pre-sleep-activities"
                        value="other"
                      />
                      <span class="checkbox-mark"></span>
                      <span>Hoạt động khác</span>
                    </label>
                  </div>
                </div>
                <div class="mb-8">
                  <label class="block text-gray-700 font-medium mb-2"
                    >9. Môi trường ngủ của bạn như thế nào?</label
                  >
                  <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mt-2">
                    <div>
                      <label class="block text-gray-600 text-sm mb-1"
                        >Độ tối:</label
                      >
                      <div class="flex items-center gap-2">
                        <span class="text-xs text-gray-500">Sáng</span>
                        <input
                          type="range"
                          min="1"
                          max="5"
                          value="3"
                          class="flex-1"
                          id="darkness-level"
                        />
                        <span class="text-xs text-gray-500">Tối hoàn toàn</span>
                      </div>
                    </div>
                    <div>
                      <label class="block text-gray-600 text-sm mb-1"
                        >Độ ồn:</label
                      >
                      <div class="flex items-center gap-2">
                        <span class="text-xs text-gray-500">Ồn</span>
                        <input
                          type="range"
                          min="1"
                          max="5"
                          value="3"
                          class="flex-1"
                          id="noise-level"
                        />
                        <span class="text-xs text-gray-500">Yên tĩnh</span>
                      </div>
                    </div>
                    <div>
                      <label class="block text-gray-600 text-sm mb-1"
                        >Nhiệt độ:</label
                      >
                      <div class="flex items-center gap-2">
                        <span class="text-xs text-gray-500">Nóng</span>
                        <input
                          type="range"
                          min="1"
                          max="5"
                          value="3"
                          class="flex-1"
                          id="temperature-level"
                        />
                        <span class="text-xs text-gray-500">Mát</span>
                      </div>
                    </div>
                    <div>
                      <label class="block text-gray-600 text-sm mb-1"
                        >Thoải mái của giường:</label
                      >
                      <div class="flex items-center gap-2">
                        <span class="text-xs text-gray-500"
                          >Không thoải mái</span
                        >
                        <input
                          type="range"
                          min="1"
                          max="5"
                          value="3"
                          class="flex-1"
                          id="bed-comfort"
                        />
                        <span class="text-xs text-gray-500">Rất thoải mái</span>
                      </div>
                    </div>
                  </div>
                </div>
                <div class="mb-8">
                  <label class="block text-gray-700 font-medium mb-2"
                    >10. Bạn có thói quen cố định trước khi đi ngủ không?</label
                  >
                  <div class="space-y-3 mt-2">
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="bedtime-routine" value="1" />
                      <span class="radio-mark"></span>
                      <span
                        >Có, tôi luôn thực hiện các hoạt động giống nhau trước
                        khi đi ngủ</span
                      >
                    </label>
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="bedtime-routine" value="2" />
                      <span class="radio-mark"></span>
                      <span>Phần lớn là có, nhưng đôi khi thay đổi</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="bedtime-routine" value="3" />
                      <span class="radio-mark"></span>
                      <span>Không, tôi không có thói quen cố định</span>
                    </label>
                  </div>
                </div>
                <div class="flex justify-between mt-10">
                  <button
                    type="button"
                    class="text-gray-500 flex items-center !rounded-button whitespace-nowrap hover:text-primary transition duration-300 prev-btn"
                    data-prev="section-2"
                  >
                    <div class="w-5 h-5 flex items-center justify-center mr-1">
                      <i class="ri-arrow-left-line"></i>
                    </div>
                    Quay lại
                  </button>
                  <button
                    type="button"
                    class="bg-primary text-white font-semibold px-6 py-3 !rounded-button whitespace-nowrap hover:bg-opacity-90 transition duration-300 next-btn"
                    data-next="section-4"
                  >
                    Tiếp tục
                    <div
                      class="w-5 h-5 flex items-center justify-center ml-1 inline-block"
                    >
                      <i class="ri-arrow-right-line"></i>
                    </div>
                  </button>
                </div>
              </div>
              <!-- Section 4: Influencing Factors -->
              <div class="question-container" id="section-4">
                <h2 class="text-2xl font-semibold text-primary mb-6">
                  Các yếu tố ảnh hưởng
                </h2>
                <div class="mb-8">
                  <label class="block text-gray-700 font-medium mb-2"
                    >12. Bạn có thường xuyên cảm thấy căng thẳng, lo lắng khi đi
                    ngủ không?</label
                  >
                  <div class="space-y-3 mt-2">
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="stress-level" value="1" />
                      <span class="radio-mark"></span>
                      <span>Không bao giờ</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="stress-level" value="2" />
                      <span class="radio-mark"></span>
                      <span>Hiếm khi</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="stress-level" value="3" />
                      <span class="radio-mark"></span>
                      <span>Thỉnh thoảng</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="stress-level" value="4" />
                      <span class="radio-mark"></span>
                      <span>Thường xuyên</span>
                    </label>
                  </div>
                </div>
                <div class="mb-8">
                  <label class="block text-gray-700 font-medium mb-2"
                    >13. Bạn có tiêu thụ các chất kích thích (caffeine, đồ uống
                    có ga) trong vòng 6 giờ trước khi đi ngủ không?</label
                  >
                  <div class="space-y-3 mt-2">
                    <label class="flex items-center custom-radio">
                      <input
                        type="radio"
                        name="caffeine-consumption"
                        value="1"
                      />
                      <span class="radio-mark"></span>
                      <span>Không bao giờ</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input
                        type="radio"
                        name="caffeine-consumption"
                        value="2"
                      />
                      <span class="radio-mark"></span>
                      <span>Hiếm khi</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input
                        type="radio"
                        name="caffeine-consumption"
                        value="3"
                      />
                      <span class="radio-mark"></span>
                      <span>Thỉnh thoảng</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input
                        type="radio"
                        name="caffeine-consumption"
                        value="4"
                      />
                      <span class="radio-mark"></span>
                      <span>Thường xuyên</span>
                    </label>
                  </div>
                </div>
                <div class="mb-8">
                  <label class="block text-gray-700 font-medium mb-2"
                    >14. Bạn có tập thể dục thường xuyên không?</label
                  >
                  <div class="space-y-3 mt-2">
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="exercise-frequency" value="1" />
                      <span class="radio-mark"></span>
                      <span>Không tập</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="exercise-frequency" value="2" />
                      <span class="radio-mark"></span>
                      <span>1-2 lần/tuần</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="exercise-frequency" value="3" />
                      <span class="radio-mark"></span>
                      <span>3-4 lần/tuần</span>
                    </label>
                    <label class="flex items-center custom-radio">
                      <input type="radio" name="exercise-frequency" value="4" />
                      <span class="radio-mark"></span>
                      <span>5+ lần/tuần</span>
                    </label>
                  </div>
                </div>
                =======
                <div class="flex justify-between mt-10">
                  <button
                    type="button"
                    class="text-gray-500 flex items-center !rounded-button whitespace-nowrap hover:text-primary transition duration-300 prev-btn"
                    data-prev="section-3"
                  >
                    <div class="w-5 h-5 flex items-center justify-center mr-1">
                      <i class="ri-arrow-left-line"></i>
                    </div>
                    Quay lại
                  </button>
                  <button
                    type="button"
                    id="submit-assessment"
                    class="bg-primary text-white font-semibold px-6 py-3 !rounded-button whitespace-nowrap hover:bg-opacity-90 transition duration-300"
                  >
                    Hoàn thành
                    <div
                      class="w-5 h-5 flex items-center justify-center ml-1 inline-block"
                    >
                      <i class="ri-check-line"></i>
                    </div>
                  </button>
                </div>
              </div>
            </form>
            <!-- Results Section -->
            <div class="result-section" id="results">
              <div class="text-center mb-8">
                <div
                  class="w-20 h-20 bg-primary bg-opacity-10 rounded-full flex items-center justify-center mx-auto mb-4"
                >
                  <i class="ri-award-line ri-2x text-primary"></i>
                </div>
                <h2 class="text-2xl font-semibold text-primary">
                  Kết quả đánh giá giấc ngủ của bạn
                </h2>
                <p class="text-gray-600 mt-2">
                  Dựa trên câu trả lời của bạn, chúng tôi đã phân tích chất
                  lượng giấc ngủ của bạn
                </p>
              </div>
              <div class="bg-gray-50 rounded-lg p-6 mb-8">
                <h3 class="text-xl font-semibold text-primary mb-4">
                  Điểm số tổng thể
                </h3>
                <div class="flex items-center justify-between mb-4">
                  <div class="text-4xl font-bold text-primary">
                    72<span class="text-xl">/100</span>
                  </div>
                  <div class="text-lg font-medium text-green-600">Khá tốt</div>
                </div>
                <div class="w-full bg-gray-200 rounded-full h-3">
                  <div
                    class="bg-primary h-3 rounded-full"
                    style="width: 72%"
                  ></div>
                </div>
                <p class="text-gray-600 mt-4">
                  Chất lượng giấc ngủ của bạn ở mức khá tốt, nhưng vẫn có thể
                  cải thiện thêm. Hãy xem các khuyến nghị chi tiết bên dưới.
                </p>
              </div>
              <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-8">
                <div class="bg-white border border-gray-200 rounded-lg p-5">
                  <div class="flex items-start">
                    <div
                      class="w-10 h-10 flex items-center justify-center bg-primary bg-opacity-10 rounded-full mr-3"
                    >
                      <i class="ri-time-line text-primary"></i>
                    </div>
                    <div>
                      <h4 class="font-semibold text-gray-800">
                        Thời lượng giấc ngủ
                      </h4>
                      <div class="flex items-center mt-2">
                        <div class="w-full bg-gray-200 rounded-full h-2 mr-2">
                          <div
                            class="bg-primary h-2 rounded-full"
                            style="width: 80%"
                          ></div>
                        </div>
                        <span class="text-sm font-medium">8/10</span>
                      </div>
                      <p class="text-sm text-gray-600 mt-2">
                        Bạn ngủ trung bình 7 giờ mỗi đêm, gần đạt mức khuyến
                        nghị cho độ tuổi của bạn.
                      </p>
                    </div>
                  </div>
                </div>
                <div class="bg-white border border-gray-200 rounded-lg p-5">
                  <div class="flex items-start">
                    <div
                      class="w-10 h-10 flex items-center justify-center bg-primary bg-opacity-10 rounded-full mr-3"
                    >
                      <i class="ri-moon-clear-line text-primary"></i>
                    </div>
                    <div>
                      <h4 class="font-semibold text-gray-800">
                        Chất lượng giấc ngủ
                      </h4>
                      <div class="flex items-center mt-2">
                        <div class="w-full bg-gray-200 rounded-full h-2 mr-2">
                          <div
                            class="bg-primary h-2 rounded-full"
                            style="width: 70%"
                          ></div>
                        </div>
                        <span class="text-sm font-medium">7/10</span>
                      </div>
                      <p class="text-sm text-gray-600 mt-2">
                        Bạn thỉnh thoảng gặp khó khăn khi đi vào giấc ngủ và đôi
                        khi tỉnh giấc giữa đêm.
                      </p>
                    </div>
                  </div>
                </div>
                <div class="bg-white border border-gray-200 rounded-lg p-5">
                  <div class="flex items-start">
                    <div
                      class="w-10 h-10 flex items-center justify-center bg-primary bg-opacity-10 rounded-full mr-3"
                    >
                      <i class="ri-home-line text-primary"></i>
                    </div>
                    <div>
                      <h4 class="font-semibold text-gray-800">
                        Môi trường ngủ
                      </h4>
                      <div class="flex items-center mt-2">
                        <div class="w-full bg-gray-200 rounded-full h-2 mr-2">
                          <div
                            class="bg-primary h-2 rounded-full"
                            style="width: 60%"
                          ></div>
                        </div>
                        <span class="text-sm font-medium">6/10</span>
                      </div>
                      <p class="text-sm text-gray-600 mt-2">
                        Môi trường ngủ của bạn còn một số yếu tố gây xao nhãng,
                        đặc biệt là độ ồn và ánh sáng.
                      </p>
                    </div>
                  </div>
                </div>
                <div class="bg-white border border-gray-200 rounded-lg p-5">
                  <div class="flex items-start">
                    <div
                      class="w-10 h-10 flex items-center justify-center bg-primary bg-opacity-10 rounded-full mr-3"
                    >
                      <i class="ri-smartphone-line text-primary"></i>
                    </div>
                    <div>
                      <h4 class="font-semibold text-gray-800">
                        Thói quen trước khi ngủ
                      </h4>
                      <div class="flex items-center mt-2">
                        <div class="w-full bg-gray-200 rounded-full h-2 mr-2">
                          <div
                            class="bg-primary h-2 rounded-full"
                            style="width: 50%"
                          ></div>
                        </div>
                        <span class="text-sm font-medium">5/10</span>
                      </div>
                      <p class="text-sm text-gray-600 mt-2">
                        Việc sử dụng thiết bị điện tử trước khi ngủ có thể đang
                        ảnh hưởng tiêu cực đến giấc ngủ của bạn.
                      </p>
                    </div>
                  </div>
                </div>
              </div>
              <div class="mb-8">
                <h3 class="text-xl font-semibold text-primary mb-4">
                  Đề xuất cải thiện giấc ngủ
                </h3>
                <div class="space-y-4">
                  <div class="bg-white border border-gray-200 rounded-lg p-5">
                    <div class="flex items-start">
                      <div
                        class="w-8 h-8 flex items-center justify-center bg-green-100 rounded-full mr-3 text-green-600 flex-shrink-0 mt-0.5"
                      >
                        <i class="ri-time-line"></i>
                      </div>
                      <div>
                        <h4 class="font-semibold text-gray-800">
                          Duy trì lịch trình ngủ đều đặn
                        </h4>
                        <p class="text-gray-600 mt-1">
                          Cố gắng đi ngủ và thức dậy vào cùng một thời điểm mỗi
                          ngày, kể cả vào cuối tuần. Điều này giúp điều chỉnh
                          đồng hồ sinh học của bạn và cải thiện chất lượng giấc
                          ngủ.
                        </p>
                      </div>
                    </div>
                  </div>
                  <div class="bg-white border border-gray-200 rounded-lg p-5">
                    <div class="flex items-start">
                      <div
                        class="w-8 h-8 flex items-center justify-center bg-blue-100 rounded-full mr-3 text-blue-600 flex-shrink-0 mt-0.5"
                      >
                        <i class="ri-smartphone-line"></i>
                      </div>
                      <div>
                        <h4 class="font-semibold text-gray-800">
                          Giảm sử dụng thiết bị điện tử
                        </h4>
                        <p class="text-gray-600 mt-1">
                          Tránh sử dụng điện thoại, máy tính bảng hoặc máy tính
                          ít nhất 1 giờ trước khi đi ngủ. Ánh sáng xanh từ các
                          thiết bị này có thể ức chế sản xuất melatonin -
                          hormone giúp bạn ngủ.
                        </p>
                      </div>
                    </div>
                  </div>
                  <div class="bg-white border border-gray-200 rounded-lg p-5">
                    <div class="flex items-start">
                      <div
                        class="w-8 h-8 flex items-center justify-center bg-purple-100 rounded-full mr-3 text-purple-600 flex-shrink-0 mt-0.5"
                      >
                        <i class="ri-home-line"></i>
                      </div>
                      <div>
                        <h4 class="font-semibold text-gray-800">
                          Tối ưu hóa môi trường ngủ
                        </h4>
                        <p class="text-gray-600 mt-1">
                          Đảm bảo phòng ngủ của bạn tối, yên tĩnh và mát mẻ. Cân
                          nhắc sử dụng rèm cản sáng, nút bịt tai hoặc máy tạo
                          tiếng ồn trắng nếu cần thiết.
                        </p>
                      </div>
                    </div>
                  </div>
                  <div class="bg-white border border-gray-200 rounded-lg p-5">
                    <div class="flex items-start">
                      <div
                        class="w-8 h-8 flex items-center justify-center bg-yellow-100 rounded-full mr-3 text-yellow-600 flex-shrink-0 mt-0.5"
                      >
                        <i class="ri-cup-line"></i>
                      </div>
                      <div>
                        <h4 class="font-semibold text-gray-800">
                          Hạn chế caffeine và đồ uống có ga
                        </h4>
                        <p class="text-gray-600 mt-1">
                          Tránh tiêu thụ caffeine (cà phê, trà, nước tăng lực)
                          và đồ uống có ga trong vòng 6 giờ trước khi đi ngủ, vì
                          chúng có thể gây khó ngủ.
                        </p>
                      </div>
                    </div>
                  </div>
                  <div class="bg-white border border-gray-200 rounded-lg p-5">
                    <div class="flex items-start">
                      <div
                        class="w-8 h-8 flex items-center justify-center bg-red-100 rounded-full mr-3 text-red-600 flex-shrink-0 mt-0.5"
                      >
                        <i class="ri-heart-pulse-line"></i>
                      </div>
                      <div>
                        <h4 class="font-semibold text-gray-800">
                          Tăng cường hoạt động thể chất
                        </h4>
                        <p class="text-gray-600 mt-1">
                          Tập thể dục thường xuyên có thể giúp bạn ngủ ngon hơn,
                          nhưng tránh tập thể dục cường độ cao trong vòng 2 giờ
                          trước khi đi ngủ.
                        </p>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
              <div class="bg-primary bg-opacity-5 rounded-lg p-6 mb-8">
                <h3 class="text-xl font-semibold text-primary mb-4">
                  Kế hoạch hành động cá nhân
                </h3>
                <p class="text-gray-600 mb-4">
                  Dựa trên kết quả đánh giá, chúng tôi đề xuất kế hoạch 7 ngày
                  sau để cải thiện giấc ngủ của bạn:
                </p>
                <div class="space-y-3">
                  <div class="flex items-start">
                    <div
                      class="w-6 h-6 flex items-center justify-center bg-primary rounded-full mr-3 text-white flex-shrink-0 mt-0.5 text-xs"
                    >
                      1
                    </div>
                    <div>
                      <p class="text-gray-700">
                        <strong>Ngày 1-2:</strong> Thiết lập lịch trình ngủ cố
                        định. Đi ngủ lúc 22:30 và thức dậy lúc 6:00.
                      </p>
                    </div>
                  </div>
                  <div class="flex items-start">
                    <div
                      class="w-6 h-6 flex items-center justify-center bg-primary rounded-full mr-3 text-white flex-shrink-0 mt-0.5 text-xs"
                    >
                      2
                    </div>
                    <div>
                      <p class="text-gray-700">
                        <strong>Ngày 3-4:</strong> Tránh sử dụng thiết bị điện
                        tử 1 giờ trước khi đi ngủ. Thay vào đó, đọc sách hoặc
                        thực hành thư giãn.
                      </p>
                    </div>
                  </div>
                  <div class="flex items-start">
                    <div
                      class="w-6 h-6 flex items-center justify-center bg-primary rounded-full mr-3 text-white flex-shrink-0 mt-0.5 text-xs"
                    >
                      3
                    </div>
                    <div>
                      <p class="text-gray-700">
                        <strong>Ngày 5-6:</strong> Cải thiện môi trường ngủ. Đảm
                        bảo phòng tối và yên tĩnh. Điều chỉnh nhiệt độ phòng phù
                        hợp.
                      </p>
                    </div>
                  </div>
                  <div class="flex items-start">
                    <div
                      class="w-6 h-6 flex items-center justify-center bg-primary rounded-full mr-3 text-white flex-shrink-0 mt-0.5 text-xs"
                    >
                      4
                    </div>
                    <div>
                      <p class="text-gray-700">
                        <strong>Ngày 7:</strong> Đánh giá lại chất lượng giấc
                        ngủ và điều chỉnh kế hoạch nếu cần.
                      </p>
                    </div>
                  </div>
                </div>
              </div>
              <div class="flex flex-col md:flex-row gap-6 mb-8">
                <div
                  class="md:w-1/2 bg-white border border-gray-200 rounded-lg p-5"
                >
                  <h3 class="text-lg font-semibold text-primary mb-3">
                    So sánh với học sinh cùng độ tuổi
                  </h3>
                  <div id="comparison-chart" class="w-full h-64"></div>
                </div>
                <div
                  class="md:w-1/2 bg-white border border-gray-200 rounded-lg p-5"
                >
                  <h3 class="text-lg font-semibold text-primary mb-3">
                    Phân tích chu kỳ giấc ngủ
                  </h3>
                  <div id="sleep-cycle-chart" class="w-full h-64"></div>
                </div>
              </div>
              <div class="bg-white border border-gray-200 rounded-lg p-6 mb-8">
                <h3 class="text-xl font-semibold text-primary mb-4">
                  Tài nguyên bổ sung
                </h3>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                  <a
                    href="#"
                    class="block bg-gray-50 hover:bg-gray-100 p-4 rounded-lg transition duration-300"
                  >
                    <div
                      class="w-10 h-10 flex items-center justify-center bg-primary bg-opacity-10 rounded-full mb-3"
                    >
                      <i class="ri-article-line text-primary"></i>
                    </div>
                    <h4 class="font-medium text-gray-800 mb-1">Bài viết</h4>
                    <p class="text-sm text-gray-600">
                      Các bài viết về giấc ngủ dành cho học sinh
                    </p>
                  </a>
                  <a
                    href="#"
                    class="block bg-gray-50 hover:bg-gray-100 p-4 rounded-lg transition duration-300"
                  >
                    <div
                      class="w-10 h-10 flex items-center justify-center bg-primary bg-opacity-10 rounded-full mb-3"
                    >
                      <i class="ri-video-line text-primary"></i>
                    </div>
                    <h4 class="font-medium text-gray-800 mb-1">Video</h4>
                    <p class="text-sm text-gray-600">
                      Hướng dẫn thư giãn và kỹ thuật ngủ ngon
                    </p>
                  </a>
                  <a
                    href="#"
                    class="block bg-gray-50 hover:bg-gray-100 p-4 rounded-lg transition duration-300"
                  >
                    <div
                      class="w-10 h-10 flex items-center justify-center bg-primary bg-opacity-10 rounded-full mb-3"
                    >
                      <i class="ri-customer-service-line text-primary"></i>
                    </div>
                    <h4 class="font-medium text-gray-800 mb-1">Tư vấn</h4>
                    <p class="text-sm text-gray-600">
                      Đặt lịch tư vấn với chuyên gia giấc ngủ
                    </p>
                  </a>
                </div>
              </div>
              <div class="flex justify-between">
                <a
                  href="https://readdy.ai/home/b380f0ce-552a-48af-8418-8add9b7b518e/57f9dbfc-02c2-4017-a79e-1c71dd711e1b"
                  data-readdy="true"
                  class="text-gray-500 flex items-center !rounded-button whitespace-nowrap hover:text-primary transition duration-300"
                >
                  <div class="w-5 h-5 flex items-center justify-center mr-1">
                    <i class="ri-arrow-left-line"></i>
                  </div>
                  Quay lại trang chủ
                </a>
                <button
                  type="button"
                  class="bg-primary text-white font-semibold px-6 py-3 !rounded-button whitespace-nowrap hover:bg-opacity-90 transition duration-300"
                >
                  Lưu kết quả
                  <div
                    class="w-5 h-5 flex items-center justify-center ml-1 inline-block"
                  >
                    <i class="ri-download-line"></i>
                  </div>
                </button>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>
    <!-- Footer -->
    <footer class="bg-gray-900 text-white pt-12 pb-6">
      <div class="container mx-auto px-4">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-8">
          <div>
            <div class="flex items-center mb-4">
              <div class="w-10 h-10 flex items-center justify-center mr-2">
                <i class="ri-moon-fill ri-2x text-lightblue"></i>
              </div>
              <h3 class="text-xl font-['Pacifico'] text-lightblue">
                SleepWell
              </h3>
            </div>
            <p class="text-gray-400 mb-4">
              Nâng cao chất lượng giấc ngủ cho học sinh THPT Việt Nam, giúp các
              em có sức khỏe tốt và đạt kết quả học tập xuất sắc.
            </p>
            <div class="flex space-x-4">
              <a
                href="#"
                class="w-8 h-8 flex items-center justify-center bg-gray-800 rounded-full hover:bg-lightblue transition duration-300"
              >
                <i class="ri-facebook-fill"></i>
              </a>
              <a
                href="#"
                class="w-8 h-8 flex items-center justify-center bg-gray-800 rounded-full hover:bg-lightblue transition duration-300"
              >
                <i class="ri-instagram-line"></i>
              </a>
              <a
                href="#"
                class="w-8 h-8 flex items-center justify-center bg-gray-800 rounded-full hover:bg-lightblue transition duration-300"
              >
                <i class="ri-youtube-line"></i>
              </a>
            </div>
          </div>
          <div>
            <h4 class="text-lg font-semibold mb-4">Liên kết nhanh</h4>
            <ul class="space-y-2">
              <li>
                <a
                  href="https://readdy.ai/home/b380f0ce-552a-48af-8418-8add9b7b518e/57f9dbfc-02c2-4017-a79e-1c71dd711e1b"
                  data-readdy="true"
                  class="text-gray-400 hover:text-white transition duration-300"
                  >Trang chủ</a
                >
              </li>
              <li>
                <a
                  href="#"
                  class="text-gray-400 hover:text-white transition duration-300"
                  >Đánh giá giấc ngủ</a
                >
              </li>
              <li>
                <a
                  href="#"
                  class="text-gray-400 hover:text-white transition duration-300"
                  >Tư vấn AI</a
                >
              </li>
              <li>
                <a
                  href="#"
                  class="text-gray-400 hover:text-white transition duration-300"
                  >Bài viết</a
                >
              </li>
              <li>
                <a
                  href="#"
                  class="text-gray-400 hover:text-white transition duration-300"
                  >Về chúng tôi</a
                >
              </li>
            </ul>
          </div>
          <div>
            <h4 class="text-lg font-semibold mb-4">Tài nguyên</h4>
            <ul class="space-y-2">
              <li>
                <a
                  href="#"
                  class="text-gray-400 hover:text-white transition duration-300"
                  >Thư viện bài viết</a
                >
              </li>
              <li>
                <a
                  href="#"
                  class="text-gray-400 hover:text-white transition duration-300"
                  >Hướng dẫn sử dụng</a
                >
              </li>
              <li>
                <a
                  href="#"
                  class="text-gray-400 hover:text-white transition duration-300"
                  >Câu hỏi thường gặp</a
                >
              </li>
              <li>
                <a
                  href="#"
                  class="text-gray-400 hover:text-white transition duration-300"
                  >Chính sách bảo mật</a
                >
              </li>
              <li>
                <a
                  href="#"
                  class="text-gray-400 hover:text-white transition duration-300"
                  >Điều khoản sử dụng</a
                >
              </li>
            </ul>
          </div>
          <div>
            <h4 class="text-lg font-semibold mb-4">Liên hệ</h4>
            <ul class="space-y-2">
              <li class="flex items-start">
                <div
                  class="w-5 h-5 flex items-center justify-center mt-1 mr-2 text-lightblue"
                >
                  <i class="ri-mail-line"></i>
                </div>
                <span class="text-gray-400">contact@sleepwell.edu.vn</span>
              </li>
              <li class="flex items-start">
                <div
                  class="w-5 h-5 flex items-center justify-center mt-1 mr-2 text-lightblue"
                >
                  <i class="ri-phone-line"></i>
                </div>
                <span class="text-gray-400">028 1234 5678</span>
              </li>
              <li class="flex items-start">
                <div
                  class="w-5 h-5 flex items-center justify-center mt-1 mr-2 text-lightblue"
                >
                  <i class="ri-map-pin-line"></i>
                </div>
                <span class="text-gray-400"
                  >123 Nguyễn Huệ, Quận 1, TP. Hồ Chí Minh</span
                >
              </li>
            </ul>
          </div>
        </div>
        <div
          class="border-t border-gray-800 pt-6 flex flex-col md:flex-row justify-between items-center"
        >
          <p class="text-gray-400 text-sm mb-4 md:mb-0">
            © 2025 SleepWell. Tất cả các quyền được bảo lưu.
          </p>
          <div class="flex space-x-4">
            <a
              href="#"
              class="text-gray-400 text-sm hover:text-white transition duration-300"
              >Chính sách bảo mật</a
            >
            <a
              href="#"
              class="text-gray-400 text-sm hover:text-white transition duration-300"
              >Điều khoản sử dụng</a
            >
            <a
              href="#"
              class="text-gray-400 text-sm hover:text-white transition duration-300"
              >Cookie</a
            >
          </div>
        </div>
      </div>
    </footer>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/echarts/5.5.0/echarts.min.js"></script>
    <script>
      document.addEventListener("DOMContentLoaded", function () {
        // Range input value display
        const sleepHours = document.getElementById("sleep-hours");
        const sleepHoursValue = document.getElementById("sleep-hours-value");
        if (sleepHours && sleepHoursValue) {
          sleepHours.addEventListener("input", function () {
            sleepHoursValue.textContent = this.value;
          });
        }
        // Sleep quality range
        const sleepQuality = document.getElementById("sleep-quality");
        const sleepQualityValue = document.getElementById("sleep-quality-value");
        if (sleepQuality && sleepQualityValue) {
          sleepQuality.addEventListener("input", function () {
            sleepQualityValue.textContent = this.value + "/10";
          });
        }
        // Navigation between sections
        const nextButtons = document.querySelectorAll(".next-btn");
        const prevButtons = document.querySelectorAll(".prev-btn");
        const progressBar = document.querySelector(".progress-bar");
        const progressText = document.getElementById("progress-text");
        const progressPercentage = document.getElementById("progress-percentage");
        nextButtons.forEach((button) => {
          button.addEventListener("click", function () {
            const currentSection = document.querySelector(
              ".question-container.active",
            );
            const nextSectionId = this.getAttribute("data-next");
            const nextSection = document.getElementById(nextSectionId);
            if (nextSection) {
              currentSection.classList.remove("active");
              nextSection.classList.add("active");
              // Update progress
              updateProgress(nextSectionId);
            }
          });
        });
        prevButtons.forEach((button) => {
          button.addEventListener("click", function () {
            const currentSection = document.querySelector(
              ".question-container.active",
            );
            const prevSectionId = this.getAttribute("data-prev");
            const prevSection = document.getElementById(prevSectionId);
            if (prevSection) {
              currentSection.classList.remove("active");
              prevSection.classList.add("active");
              // Update progress
              updateProgress(prevSectionId);
            }
          });
        });
        function updateProgress(sectionId) {
          let progress = 0;
          let sectionText = "";
          switch (sectionId) {
            case "section-1":
              progress = 25;
              sectionText = "Phần 1/4: Thời lượng giấc ngủ";
              break;
            case "section-2":
              progress = 50;
              sectionText = "Phần 2/4: Chất lượng giấc ngủ";
              break;
            case "section-3":
              progress = 75;
              sectionText = "Phần 3/4: Thói quen trước khi ngủ";
              break;
            case "section-4":
              progress = 100;
              sectionText = "Phần 4/4: Các yếu tố ảnh hưởng";
              break;
          }
          progressBar.style.width = progress + "%";
          progressText.textContent = sectionText;
          progressPercentage.textContent = progress + "%";
        }
        // Submit assessment
        const submitButton = document.getElementById("submit-assessment");
        const assessmentForm = document.getElementById("sleep-assessment");
        const resultsSection = document.getElementById("results");
        if (submitButton) {
          submitButton.addEventListener("click", function () {
            // Hide the form and show results
            assessmentForm.style.display = "none";
            resultsSection.style.display = "block";
            // Initialize charts
            initComparisonChart();
            initSleepCycleChart();
          });
        }
        // Charts initialization
        function initComparisonChart() {
          const chartDom = document.getElementById("comparison-chart");
          if (!chartDom) return;
          const myChart = echarts.init(chartDom);
          const option = {
            animation: false,
            tooltip: {
              trigger: "axis",
              backgroundColor: "rgba(255, 255, 255, 0.8)",
              borderColor: "#ddd",
              borderWidth: 1,
              textStyle: {
                color: "#333",
              },
            },
            legend: {
              data: ["Bạn", "Trung bình"],
              bottom: 0,
            },
            grid: {
              left: "3%",
              right: "4%",
              bottom: "15%",
              top: "3%",
              containLabel: true,
            },
            xAxis: {
              type: "category",
              data: ["Thời lượng", "Chất lượng", "Môi trường", "Thói quen"],
              axisLine: {
                lineStyle: {
                  color: "#ddd",
                },
              },
              axisLabel: {
                color: "#1f2937",
              },
            },
            yAxis: {
              type: "value",
              max: 10,
              axisLine: {
                lineStyle: {
                  color: "#ddd",
                },
              },
              axisLabel: {
                color: "#1f2937",
              },
              splitLine: {
                lineStyle: {
                  color: "#eee",
                },
              },
            },
            series: [
              {
                name: "Bạn",
                type: "bar",
                data: [8, 7, 6, 5],
                itemStyle: {
                  color: "rgba(87, 181, 231, 1)",
                },
                barWidth: "30%",
              },
              {
                name: "Trung bình",
                type: "bar",
                data: [7.2, 6.8, 6.5, 5.8],
                itemStyle: {
                  color: "rgba(141, 211, 199, 1)",
                },
                barWidth: "30%",
              },
            ],
          };
          myChart.setOption(option);
          window.addEventListener("resize", function () {
            myChart.resize();
          });
        }
        function initSleepCycleChart() {
          const chartDom = document.getElementById("sleep-cycle-chart");
          if (!chartDom) return;
          const myChart = echarts.init(chartDom);
          const option = {
            animation: false,
            tooltip: {
              trigger: "axis",
              backgroundColor: "rgba(255, 255, 255, 0.8)",
              borderColor: "#ddd",
              borderWidth: 1,
              textStyle: {
                color: "#333",
              },
            },
            grid: {
              left: "3%",
              right: "4%",
              bottom: "3%",
              top: "3%",
              containLabel: true,
            },
            xAxis: {
              type: "category",
              data: ["22:00", "23:30", "01:00", "02:30", "04:00", "05:30", "07:00"],
              axisLine: {
                lineStyle: {
                  color: "#ddd",
                },
              },
              axisLabel: {
                color: "#1f2937",
              },
            },
            yAxis: {
              type: "category",
              data: ["Tỉnh táo", "REM", "Ngủ nhẹ", "Ngủ sâu"],
              axisLine: {
                lineStyle: {
                  color: "#ddd",
                },
              },
              axisLabel: {
                color: "#1f2937",
              },
            },
            series: [
              {
                name: "Chu kỳ giấc ngủ",
                type: "line",
                smooth: true,
                data: [0, 2, 3, 2, 3, 1, 0],
                lineStyle: {
                  color: "rgba(87, 181, 231, 1)",
                  width: 3,
                },
                symbol: "none",
                areaStyle: {
                  color: {
                    type: "linear",
                    x: 0,
                    y: 0,
                    x2: 0,
                    y2: 1,
                    colorStops: [
                      {
                        offset: 0,
                        color: "rgba(87, 181, 231, 0.2)",
                      },
                      {
                        offset: 1,
                        color: "rgba(87, 181, 231, 0.0)",
                      },
                    ],
                  },
                },
              },
            ],
          };
          myChart.setOption(option);
          window.addEventListener("resize", function () {
            myChart.resize();
          });
        }
      });
    </script>
  </body>
</html>
